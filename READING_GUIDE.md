# VeighNa (vnpy) 源码阅读指南

> 适用版本：**4.5.0**（本仓库 = 上游 vnpy/vnpy master 4.5.0 + 本地生产定制，见 [§2.3](#23-本仓库相对上游的本地定制)）
> 目标读者：希望全面、准确把握 vnpy 总体结构、模块组成与关键实现逻辑的开发者。
> 用法：先通读 §1 建立全局图景，再按 §5 的阅读路线配合源码逐模块精读；§3 是每个模块的"细读地图"，所有关键结论都标注了 `文件:行号` 便于跳转核对。

---

## 目录

- [一、总体架构与设计思想](#一总体架构与设计思想)
- [二、仓库布局与工程化](#二仓库布局与工程化)
- [三、模块细读指南](#三模块细读指南)
  - [3.1 vnpy/event — 事件引擎（一切的心跳）](#31-vnpyevent--事件引擎一切的心跳)
  - [3.2 vnpy/trader — 交易核心](#32-vnpytrader--交易核心)
  - [3.3 vnpy/trader/ui — 桌面界面](#33-vnpytraderui--桌面界面)
  - [3.4 vnpy/chart — K 线图表](#34-vnpychart--k-线图表)
  - [3.5 vnpy/rpc — 跨进程 RPC](#35-vnpyrpc--跨进程-rpc)
  - [3.6 vnpy/alpha — AI 量化研究（概览）](#36-vnpyalpha--ai-量化研究概览)
- [四、外部插件生态与二次开发](#四外部插件生态与二次开发)
- [五、推荐阅读路线](#五推荐阅读路线)
- [六、常见疑问与易踩的坑](#六常见疑问与易踩的坑)

---

## 一、总体架构与设计思想

### 1.1 一句话架构

vnpy 是一个**事件驱动的量化交易框架内核**：外部行情/交易网关（gateway）把数据以事件形式推入一个中心事件引擎（EventEngine），核心交易层（trader）和所有上层应用（app）都通过注册事件处理器来消费数据、通过 MainEngine 的路由方法向网关发出请求；网关、应用、数据库、数据服务全部是**运行时动态加载的外部插件包**（`vnpy_xxx`），核心仓库只定义抽象契约。

### 1.2 分层结构图

```
                ┌─────────────────────────────────────────────────┐
                │              外部应用层（独立 pip 包）              │
                │  vnpy_ctastrategy  vnpy_spreadtrading  vnpy_algotrading │
                │  vnpy_datamanager  vnpy_optionmaster  ...           │
                └───────────────▲─────────────────────▲─────────────┘
                                │ add_app() 注册       │ 订阅事件 / 调用路由方法
        ┌───────────────────────┴───────────────────────┴───────────────┐
        │                      vnpy 核心框架（本仓库）                     │
        │                                                              │
        │   ┌────────────┐   put(Event)   ┌──────────────────────┐     │
        │   │  gateway    │──────────────▶│   EventEngine         │─────┼──▶ OmsEngine（缓存快照）
        │   │ (外部插件)   │               │  Queue + 派发线程       │     │    LogEngine（日志落盘）
        │   │ CTP/IB/XTP  │◀──────────────│  + 每秒 Timer 事件     │     │    EmailEngine / WechatEngine
        │   └────────────┘  send_order等   └──────────┬───────────┘     │    各 App 的 Engine（外部包）
        │        ▲          路由请求                  │ 事件分发          │
        │        │                                  ▼                  │
        │   ┌────┴─────┐                      ┌──────────────┐          │
        │   │MainEngine │───持有全部引擎/网关/APP │ vnpy/trader/ui │          │
        │   └──────────┘                      │ (Qt 主线程消费)  │          │
        │                                    └──────────────┘          │
        │   vnpy/chart（K线图）  vnpy/rpc（分布式）  vnpy/alpha（ML投研）    │
        └──────────────────────────────────────────────────────────────┘
                ┌─────────────────────────────────────────────────┐
                │        基础设施插件（独立 pip 包，按名动态加载）          │
                │   database: vnpy_sqlite / vnpy_mysql / ...        │
                │   datafeed: vnpy_rqdata / vnpy_xt / ...           │
                └─────────────────────────────────────────────────┘
```

### 1.3 五个核心设计思想

阅读任何一部分代码前，先记住这五条贯穿全局的设计决策，它们解释了"为什么代码长这样"：

1. **事件驱动解耦**。生产者（网关回调线程）与消费者（OMS、UI、策略引擎）互不知晓，唯一媒介是 `Event(type, data)` 经队列投递（`vnpy/event/engine.py:16`）。好处：单线程串行消费天然免锁；新增消费者零侵入。
2. **双通道事件命名**。每个数据回调推两类事件：通用类型（`eTick.`）+ 具体 ID 类型（`eTick.rb2410.SHFE`），见 `vnpy/trader/gateway.py:99-105`。因此策略可以只订某一合约的行情而不必自己过滤。事件常量都以 `.` 结尾就是为了直接字符串拼接（`vnpy/trader/event.py:7-13`）。
3. **微内核 + 插件化**。核心只含 `MainEngine`/`EventEngine`/数据模型/抽象基类；gateway、app、database、datafeed 都是外部包，靠**命名约定**动态导入：`import_module(f"vnpy_{SETTINGS['database.name']}")`（`vnpy/trader/database.py:154`）。`TRADER_DIR` 还会被加入 `sys.path`（`vnpy/trader/utility.py:66`），让放在 `.vntrader/` 目录下的网关也能被发现。
4. **统一数据模型**。所有流转对象都是 `@dataclass`，在 `__post_init__` 里自动派生全局唯一键（`vt_symbol`、`vt_orderid`、`vt_positionid`…，`vnpy/trader/object.py:132-135`）。`vt_` 前缀 = "VeighNa 全局"，解决不同网关 orderid/symbol 可能撞车的多账户归一问题。
5. **抽象契约先行**。`BaseGateway`（`vnpy/trader/gateway.py:37`）、`BaseApp`（`vnpy/trader/app.py:14`）、`BaseEngine`（`vnpy/trader/engine.py:63`）、`BaseDatabase`（`vnpy/trader/database.py:56`）、`BaseDatafeed`（`vnpy/trader/datafeed.py:14`）各自以 docstring 规定实现义务（如网关必须线程安全、非阻塞、自动重连、推送数据不可变）。读这些基类 = 读整个生态的接口规范。

### 1.4 两条主数据流（务必先在脑中跑通）

**行情流（被动推送方向）**：

```
柜台/交易所 ──SDK回调──▶ Gateway.on_tick(tick)          # 网关后台线程，构造 TickData
            └─▶ EventEngine.put(Event("eTick.", tick))
                └─▶ Event("eTick.rb2410.SHFE", tick)    # 双通道（gateway.py:104-105）
        EventEngine 派发线程从 Queue 取出 ──▶ 依次调用:
            ① OmsEngine.process_tick_event   # 缓存最新快照（engine.py:413）
            ② 各 Monitor 的 signal.emit      # Qt 跨线程信号 → GUI 线程刷新表格
            ③ 策略引擎/App 注册的 handler     # 如 CTA 引擎的 on_tick 分发
```

**委托流（主动请求方向）**：

```
策略/UI ──▶ MainEngine.send_order(req, gateway_name)    # 路由 + write_log（engine.py:265）
            （上层如 CTA 引擎会先经 convert_order_request 拆平今/平昨）
        ──▶ Gateway.send_order(req) ──▶ 柜台
        ◀── 柜台回报 ── Gateway.on_order/on_trade ──▶ 事件 ──▶ OmsEngine 更新缓存
            与 OffsetConverter/PositionHolding（converter.py）维护今昨仓与冻结
```

### 1.5 线程模型总览

| 线程 | 谁创建 | 职责 |
|---|---|---|
| 事件派发线程 | `EventEngine._thread`（`event/engine.py:52`） | 死循环从 Queue 取事件调 handler —— **所有事件处理器都在这一个线程里串行执行** |
| Timer 线程 | `EventEngine._timer`（`event/engine.py:53`） | 每 1 秒 put 一个 `EVENT_TIMER`，供定时任务用 |
| 网关回调线程(s) | 外部 SDK（如 CTP 的 C++ 线程） | 调 `on_tick` 等回调 → 只做 `put`，天然线程安全 |
| GUI 主线程 | `create_qapp()` | Qt 事件循环；事件线程通过 `QtCore.Signal.emit` 跨线程投递进来 |
| Email/WeChat 工作线程 | `EmailEngine`/`WechatEngine`（`engine.py:634`/`:799`） | 独立队列 + 发送循环，避免阻塞事件线程 |

> 关键推论：事件处理器（包括所有策略的 on_tick/on_bar）是**单线程串行**的，处理器内部不需要加锁；但**绝不能在处理器里做阻塞操作**（如同步查询、sleep），否则会卡住整个平台的事件流转。

---

## 二、仓库布局与工程化

### 2.1 目录地图

```
vnpy/                        # ← 核心框架包（本仓库主体）
├── __init__.py              # 仅 __version__ = "4.5.0"
├── event/engine.py          # 事件引擎（147 行，最小的核心）
├── trader/                  # 交易核心（§3.2 细读）
│   ├── object.py  constant.py  event.py  engine.py  gateway.py  app.py
│   ├── converter.py  utility.py  optimize.py  wechat.py
│   ├── setting.py  logger.py  database.py  datafeed.py
│   ├── locale/              # gettext 国际化 + babel 编译钩子
│   └── ui/                  # PySide6 桌面界面（§3.3）
├── chart/                   # pyqtgraph K 线图表（§3.4）
├── rpc/                     # ZMQ 跨进程 RPC（§3.5）
└── alpha/                   # AI 量化研究模块（§3.6）
ctp_verification/            # 【本地新增】CTP 穿透验证工具（非上游内容）
examples/                    # no_ui 守护进程、rpc、K线图、alpha_research notebook 等
tests/                       # 全离线 pytest（合成数据，无需网络/网关）
docs/                        # 文档站源文件（community/elite/fusion 三层）
```

各文件行数规模（体感参考）：`ui/widget.py` 1796 > `utility.py` 1304 > `engine.py` 887 > `converter.py` 448 > `object.py` 427 > `gateway.py` 278 > `optimize.py` 275 > `database.py` 165 > `constant.py` 160 > `event/engine.py` 147。**核心交易层合计约 5000 行**，一天精读完全可行。

### 2.2 工程化要点

- **构建**：`pyproject.toml` 用 hatchling；版本号从 `vnpy/__init__.py` 正则提取（`pyproject.toml:71-73`）；构建时自定义钩子 `locale/build_hook.py` 用 babel 把 `.po` 编译成 `.mo` 并强制打进 wheel（`pyproject.toml:82-86`）。
- **依赖**：运行时硬依赖 PySide6/pyqtgraph/qdarkstyle（UI）、numpy/ta-lib（指标）、deap（遗传算法优化）、pyzmq（RPC）、loguru（日志）等（`pyproject.toml:25-41`）；AI 研究栈（polars/torch/lightgbm…）全部放在可选 extra `[alpha]`，不装也能跑交易核心（`pyproject.toml:44-52`）。
- **Lint/类型**：ruff 选 `B,E,F,UP,W` 且不检查行宽；mypy 严格模式（`disallow_untyped_defs` 等，`pyproject.toml:102-115`）——**所有函数必须完整注解**，这解释了源码里密密麻麻的类型标注和 `@overload`。
- **CI**：`.github/workflows/pythonapp.yml`（Windows + Python 3.13）：`ruff check .` → `mypy vnpy` → `pytest tests` → `uv build`。PR 目标分支是 **`dev`** 不是 `master`。
- **测试**：`tests/conftest.py` 在任何 `vnpy` import 之前 `os.chdir` 到带空 `.vntrader/` 的临时目录并关闭文件/控制台日志（`tests/conftest.py:13-24`）——因为 `TRADER_DIR` 和 `SETTINGS` 都在 **import 时**求值，顺序错了就会污染真实用户配置。写任何新测试都要遵守这个模式。

### 2.3 本仓库相对上游的本地定制

本仓库 origin 为 `acericyang/vnpy_dev`，已同步 upstream 4.5.0 并叠加生产定制（`git diff upstream/master --stat`）：

| 位置 | 性质 |
|---|---|
| `ctp_verification/` 整个模块、`tests/test_ctp_monitor.py`、`examples/veighna_trader/run_ctptest.py`、`examples/alpha_research/backtesting_demo_synthetic.py` | 本地新增（CTP 穿透验证项目，详见其内部 `设计文档.md`/`tasks.md`） |
| `vnpy/trader/logger.py:55` | 日志文件名前缀改为 `client_ywbfuture_YYYYMMDD.log`（上游为 `vt_`） |
| `vnpy/trader/ui/qt.py:24,37`、`mainwindow.py:52` | 应用名/窗口标题改为 `client_ywbfuture_1.0.0`，图标换 `ywb.ico` |
| `vnpy/trader/ui/mainwindow.py`、`qt.py` | 移除"社区论坛/求助"等外链入口 |
| `vnpy/chart/widget.py:53` | 图表窗口标题去掉 "of VeighNa" |

> 注意：**微信通知（WechatEngine/wechat.py）是上游 4.5.0 自带功能**，不是本地加的（diff 中无此文件）。阅读上游文档遇到出入时，以 `git diff upstream/master` 的结果为准。

---

## 三、模块细读指南

### 3.1 vnpy/event — 事件引擎（一切的心跳）

**文件**：`vnpy/event/engine.py`（147 行）。建议作为第一个精读的文件——它是全平台最核心也最简单的组件。

**结构**：

- `Event(type, data)`（`engine.py:16`）：极简二元组。type 是字符串，data 任意对象。
- `HandlerType`（`engine.py:32`）：`Callable[[Event], None]` 的别名。
- `EventEngine`（`engine.py:35`）：
  - `__init__(interval=1)`：创建 `Queue`、两个 `Thread`（派发 + 定时器）、`defaultdict(list)` 型 `_handlers` 与普通 list 型 `_general_handlers`（`engine.py:44-55`）。
  - `_run()`（`engine.py:57`）：`self._queue.get(block=True, timeout=1)` —— **带 1 秒超时的阻塞取件**是优雅退出的关键：`stop()` 只置 `_active=False`，最多 1 秒后循环感知并退出（`engine.py:99-105`）。
  - `_process()`（`engine.py:68`）：先分发给订阅了该 type 的 handler 列表，再分发给所有 general handler。**异常未捕获**——一个 handler 抛异常会中断本轮分发（这是阅读时要意识到的边界行为）。
  - `_run_timer()`（`engine.py:82`）：sleep(interval) 后 put `EVENT_TIMER`。全平台的"心跳"，任何需要定时（如 CTA 引擎的定时撤单检查、UI 状态刷新）都订阅它。
  - `register/unregister`（`engine.py:113/122`）：按 type 注册，**同一函数对同一 type 只注册一次**（幂等）；列表空了会 pop 掉 dict key 防泄漏。
  - `register_general/unregister_general`（`engine.py:134/141`）：监听所有事件的旁路（典型用户：日志收集、rpc 转发）。

**细读检查点**：
1. 为什么 handler 用列表而非集合？（保持注册顺序、函数可哈希但无序需求）
2. `stop()` 里为什么先 join timer 再 join thread？`_process` 里如果 handler 慢会怎样？（背压堆积在无界 Queue 中）
3. 对应测试：`tests/test_event.py`。

### 3.2 vnpy/trader — 交易核心

#### 3.2.0 文件地图

| 文件 | 行数 | 一句话职责 |
|---|---|---|
| `object.py` | 427 | 全部数据对象与请求对象（dataclass） |
| `constant.py` | 160 | 8 组业务枚举（带 i18n） |
| `event.py` | 14 | 事件类型字符串常量 |
| `engine.py` | 887 | MainEngine + 4 个内置功能引擎 |
| `gateway.py` | 278 | 网关抽象基类与事件推送协议 |
| `app.py` | 26 | 应用插件声明基类 |
| `converter.py` | 448 | 今昨仓/锁仓/净仓转换（中国期货特色） |
| `utility.py` | 1304 | 目录/JSON/取整工具 + BarGenerator + ArrayManager |
| `database.py` | 165 | 数据库抽象 + 动态加载 |
| `datafeed.py` | 74 | 数据服务抽象 + 动态加载 |
| `setting.py` | 43 | 全局配置默认值与加载 |
| `logger.py` | 59 | loguru 落盘配置 |
| `optimize.py` | 275 | 穷举/遗传算法参数优化 |
| `wechat.py` | 315 | 微信 iLink 推送协议实现 |

#### 3.2.1 object.py — 数据模型

继承树：`BaseData`（`object.py:17`，仅 `gateway_name` + `extra`）→ 9 个推送数据类；5 个请求类独立无基类。

- **推送数据**：`TickData`（`:30`，五档买卖盘 + 涨跌停 + 日统计）、`BarData`（`:88`）、`OrderData`（`:112`，含 `is_active()`（`:137`，基于 `ACTIVE_STATUSES` 集合 `:14`）与 `create_cancel_request()`（`:143`））、`TradeData`（`:154`，一笔回报可多次成交）、`PositionData`（`:179`，`yd_volume` 昨仓是中国期货关键字段）、`AccountData`（`:201`，`available = balance - frozen` 在 `__post_init__` 派生）、`LogData`（`:219`）、`ContractData`（`:233`，`net_position/stop_supported/history_data` 及全套期权字段）、`QuoteData`（`:265`，做市双边报价）。
- **请求对象**：`SubscribeRequest`（`:306`）、`OrderRequest`（`:320`，其 `create_order_data(orderid, gateway_name)`（`:339`）是"请求→委托回报"的标准转换器，网关必须用它）、`CancelRequest`（`:359`）、`HistoryRequest`（`:374`）、`QuoteRequest`（`:391`）。
- **设计要点**：所有 `vt_*` 键都在 `__post_init__` 里拼接（如 `vt_orderid = f"{gateway_name}.{orderid}"`，`:135`）；`ContractData` 的布尔开关（`net_position` 等）直接驱动后续 converter 与网关行为，是"合约能力协商"的载体。

#### 3.2.2 constant.py + event.py — 枚举与事件

- 枚举值多用 `_(...)` 包裹做 gettext 翻译（`constant.py:14` 等）：中文是源语言，英文是翻译目标。
- `OrderType` 含中国特有的 FAK/FOK/RFQ（`constant.py:68-70`）；`Exchange` 覆盖国内 15 个 + 全球主流 + `LOCAL/GLOBAL` 兜底（`constant.py:82-139`）。
- `Interval`：`1m/1h/d/w/tick`（`constant.py:152-160`）。
- `event.py` 的事件常量**尾带 `.`**（`event.py:7-13`），专为拼接具体 ID：`EVENT_TICK + tick.vt_symbol`。`EVENT_LOG` 无尾点（日志没有具体对象 ID）。

#### 3.2.3 engine.py — MainEngine 与内置引擎

**MainEngine**（`engine.py:89`）是组装根（composition root）：

- `__init__`（`:94`）：启动事件引擎 → `os.chdir(TRADER_DIR)`（`:109`，**所有相对路径从此锚定在 .vntrader/，读代码时要注意这个副作用**）→ `init_engines()`。
- `init_engines()`（`:149`）：注册 Log/Oms/Email/Wechat 四引擎，并把 OMS 的 18 个查询/转换方法**绑定到 MainEngine 自身属性**（`:156-174`）——这就是为什么 `main_engine.get_tick(...)` 能直接用，本质是对 `engines["oms"]` 方法的引用转发，省一层 `get_engine("oms")`。
- 装配三件套：`add_engine`（`:112`）、`add_gateway`（`:120`，用 `gateway_class.default_name` 命名、把网关的 `exchanges` 汇入全局列表）、`add_app`（`:139`，实例化 `BaseApp` 并 `add_engine(app.engine_class)`——**app 的 engine 归 MainEngine 统一生命周期管理**）。
- 路由方法：`connect/subscribe/send_order/cancel_order/send_quote/cancel_quote/query_history`（`:245-319`），模式统一：按名查网关 → `write_log` 审计 → 转发。**核心层不缓存任何委托状态**，只做路由与日志。
- `close()`（`:321`）：顺序讲究——先 `event_engine.stop()`（停掉 timer 防止新事件唤醒已关闭的引擎），再逐个 `engine.close()`，最后 `gateway.close()`。

**OmsEngine**（`engine.py:375`）——订单/行情缓存中枢：

- 7 组快照 dict（ticks/orders/trades/positions/accounts/contracts/quotes，`:386-392`）+ 2 组活动子集（`:394-395`）+ 每网关一个 `OffsetConverter`（`:397`）。
- `register_event`（`:401`）订阅全部 7 类事件；各 `process_*` 的共同模式 = "写缓存 + 更新活动集合 + 喂给 OffsetConverter"。
- `process_contract_event`（`:470`）：收到某网关**第一个合约**时才创建该网关的 converter——所以"合约事件先于交易事件到达"是隐含时序依赖（对应测试 `tests/test_engine.py:138` 正是验证这个边界：没有合约前 convert 直通不拆单）。
- `convert_order_request`（`:599`）是上层（CTA 引擎等）拆分平今/平昨委托的入口。

**LogEngine**（`:338`）：订阅 `EVENT_LOG` → loguru 按 `SETTINGS["log.active"]` 开关落盘（`:361-368`）。日志走向是"事件 → LogEngine → loguru → console+文件"两级流。

**EmailEngine**（`:623`）：队列 + 后台线程 + SMTP_SSL；首次发邮件才 `start()`（惰性启动，`:642-644`）。

**WechatEngine**（`:701`）：配置存 `wechat_setting.json`；`bind/unbind` 扫码绑定（`:769/:781`）；发送线程做**限频合并**（默认 60s 一批，`:850-856`）与 `SessionExpired` 重排队（`:869-875`）。底层协议在 `wechat.py`（`Credentials/send_text/WeixinError`）。

#### 3.2.4 gateway.py — 网关契约（写网关必读）

`BaseGateway`（`gateway.py:37`）类 docstring（`:42-74`）本身就是实现规范，四条硬性要求：**线程安全、所有方法非阻塞、断线自动重连、推送给 on_xxx 的数据构造后不可再改（缓存必须 copy）**。

- 类属性三件套：`default_name` / `default_setting`（ConnectDialog 据此自动生成连接表单）/ `exchanges`（`exchange.py` 对应枚举列表）。
- `on_event`（`:92`）只做 `event_engine.put` —— 这就是网关回调线程与事件线程的唯一交接点。
- **双事件推送**：`on_tick/on_trade/on_order/on_position/on_account/on_quote` 各推"通用 + 具体 ID"两个事件（`:99-145`）；`on_contract` 只推通用（`:153`）。
- 抽象方法：`connect/close/subscribe/send_order/cancel_order/query_account/query_position`；`send_quote/cancel_quote/query_history` 提供默认空实现（`:229-272`，不支持的网关可以不实现）。
- `send_order` 的实现协议（`:202-217` docstring）：用 `req.create_order_data()` 生成 OrderData → 分配网关内唯一 orderid → 发送成功置 `SUBMITTING`/失败置 `REJECTED` 并回调 `on_order` → **返回 vt_orderid**。这个返回值约定是上层追踪委托的锚点。

#### 3.2.5 converter.py — 今昨仓转换（中国期货特色的精华）

背景：上期所/能源中心（SHFE/INE）平今仓与平昨仓手续费不同且必须显式声明；其他市场 `CLOSE` 即可。vnpy 把这套复杂性封装在两个类里，让上层策略只写"买/卖 N 手"：

- **`PositionHolding`**（`converter.py:22`）：单合约的多/空 × 总/今/昨 × 持仓/冻结 共 18 个计数器（`:36-50`）。
  - `update_position`（`:52`）：从网关持仓回报同步，今仓 = 总仓 - 昨仓。
  - `update_order`（`:65`）：维护活动委托集合后**全量重算冻结**（`calculate_frozen`，`:131`）——冻结量是推导值而非增量维护，避免回报乱序出错。
  - `update_trade`（`:88`）：按开平方向更新今昨仓；**SHFE/INE 的 `CLOSE` 优先平昨**（`:100-103`），其他市场先平今、不够再回补昨（`:104-107`）。
  - 三个转换器：
    - `convert_order_request_shfe`（`:192`）：把一笔 `CLOSE` 拆成 `CLOSETODAY + CLOSEYESTERDAY` 两腿；可用量不足返回空列表（拒单）。
    - `convert_order_request_lock`（`:228`）：**锁仓模式**——非 SHFE 市场若有今仓对手方向，直接开仓"锁住"而不平仓（省平今手续费或避免 T+0 限制）；无今仓则先平昨再开。
    - `convert_order_request_net`（`:270`）：**净仓模式**——把方向委托翻译成"先平后开"，SHFE/INE 同样要拆今昨。
- **`OffsetConverter`**（`:340`）：每网关一个；按 vt_symbol 惰性创建 `PositionHolding`（`:397`）；`is_convert_required`（`:436`）对 `net_position=True` 的合约（股票/外盘）直接跳过转换。
- 配套测试 `tests/test_converter.py`（332 行）覆盖了各转换分支，读完源码跑一遍测试是最快的验证方式。

#### 3.2.6 utility.py — 运行时目录、数值工具、K 线合成、指标容器

四块内容按序读：

1. **目录机制**（`:40-92`）：`_get_trader_dir(".vntrader")`——cwd 下有 `.vntrader` 就用它，否则 `~/.vntrader`（自动创建）；`TRADER_DIR` 加入 `sys.path`（`:66`）；`load_json/save_json`（`:95/:111`）固定 UTF-8 + indent=4。所有 JSON 配置（vt_setting.json、connect_ctp.json…）都住在 TEMP_DIR。
2. **数值工具**（`:126-170`）：`round_to/floor_to/ceil_to` 用 `Decimal` 做价格按 tick 取整（避免浮点误差）；`get_digits` 由 pricetick 反推小数位（UI 显示用）。
3. **`BarGenerator`**（`:173`）——策略开发的标准构建块：
   - `update_tick`（`:211`）：tick→1 分钟 bar。分钟切换时先把旧 bar 的 datetime 截断到整分再回调（`:227-229`）；成交量用**与上一 tick 的差分累计**（`:262-263`）；日线级 high/low 从 tick 的累计日高低里"吸收"新极值（`:255-260`）。
   - `update_bar`（`:270`）按 interval 分流：分钟窗口（`:281`，x 必须整除 60，`(minute+1) % window == 0` 时推送）、小时（`:321`，minute==59 或跨小时收线，多小时窗口在 `on_hour_bar`（`:402`）再折叠）、日线（`:444`，必须传 `daily_end` 收盘时刻，到点推送并把 datetime 归一到当日零点）。
   - `generate`（`:490`）：强推未完结的 1 分钟 bar（收盘竞价的最后一段数据靠它落地）。
4. **`ArrayManager`**（`:504`）：固定长度（默认 100）的 OHLCV+turnover+open_interest 滚动 numpy 数组（`update_bar` 用切片平移，`:533-547`）；`inited` 在攒满 size 后置 True（策略用它判断预热完成）；封装 40+ 个 talib 指标（sma/ema/macd/boll/atr/keltner/donchian/stoch/sar…），统一 `array=False` 返回最新值 / `array=True` 返回整列的接口约定（`:598-611` 的 `@overload` 三连是典型写法）。
5. 末尾的 `virtual`（`:1298`）只是文档性装饰器，标记"子类可覆写"。

#### 3.2.7 database.py / datafeed.py / setting.py / logger.py / app.py / optimize.py

- **database.py**：`BaseDatabase` 定义 save/load/delete/overview 共 8 个抽象方法（bar 与 tick 两套）；`get_database()`（`:143`）模块级单例，按 `SETTINGS["database.name"]` 动态导入 `vnpy_<name>`，失败兜底 `vnpy_sqlite`（`:159-162`）。`DB_TZ`/`convert_tz`（`:18/:21`）统一数据库时区。
- **datafeed.py**：同款套路。未配置时返回 no-op 的 `BaseDatafeed` 实例（`query_bar_history` 打印提示并返回空，`:25-30`）——历史数据服务（RQData/迅投研等）只是可选增强。
- **setting.py**：`SETTINGS` 字典 = 内置默认值 + `vt_setting.json` 覆盖（`:42-43`）。分 font/log/email/datafeed/database 五组。**import 即求值**，改配置要重启进程。
- **logger.py**：loguru，格式带 `gateway_name` extra（`:27-32`）；console + `log/` 目录按日落盘。本地定制见 §2.3。
- **app.py**：`BaseApp` 七个类属性声明（`:19-25`）是应用插件的完整契约：`app_name`（注册键）/`app_module`（动态导入用）/`app_path`/`display_name`（菜单名）/`engine_class`/`widget_name`（UI 类名字符串）/`icon_name`。**注意 app.py 只有声明没有行为**——引擎逻辑在外部包的 engine 里，UI 在外部包的 `ui` 子模块里。
- **optimize.py**：给策略回测做参数寻优的通用设施。`OptimizationSetting`（`:32`）声明参数空间（固定值或 start/end/step 区间），`generate_settings`（`:81`）做笛卡尔积；`run_bf_optimization`（`:116`）穷举：`ProcessPoolExecutor` + **spawn 上下文**（Windows 安全）+ tqdm；`run_ga_optimization`（`:150`）遗传算法：deap 的 `eaMuPlusLambda` + NSGA2 选择，跨进程 `manager.dict()` 缓存已评估参数组合去重（`ga_evaluate`，`:257`）。

#### 3.2.8 locale — 国际化

`vnpy/trader/locale/__init__.py:11`：import 时 `gettext.translation("vnpy", localedir, fallback=True)`，`_` 即 gettext 查找。源语言中文，`.po` 翻译编译成 `.mo`（gitignored）由构建钩子生成。业务代码只需 `from .locale import _` 后包裹用户可见字符串。

### 3.3 vnpy/trader/ui — 桌面界面

**文件**：`__init__.py`（转发导出 `create_qapp`/`MainWindow`）、`qt.py`（132 行）、`mainwindow.py`（365 行）、`widget.py`（1796 行，本模块主体）、`ico/`（图标）。技术栈 PySide6 + pyqtgraph + qdarkstyle。

#### 3.3.1 qt.py — QApplication 工厂与全局异常兜底

`create_qapp()`（`qt.py:24`）：
- `QApplication` + `qdarkstyle` 暗色主题（`:29-30`）+ `SETTINGS` 里的字体（`:33-34`）+ 应用图标（`:37`）；
- Windows 下 `SetCurrentProcessExplicitAppUserModelID`（`:41-44`）让任务栏正确分组；
- **全局异常捕获**（`:47-76`）：同时接管 `sys.excepthook`（主线程）与 `threading.excepthook`（后台线程），异常文本经 `ExceptionWidget.signal.emit` 弹窗——`signal` 是 `QtCore.Signal(str)`（`:85`），emit 发生在异常线程、Qt 跨线程信号自动排队投递到 GUI 线程显示。这个"signal 跨线程投递"模式是整个 UI 层与事件引擎衔接的同款机制，先在这里看懂它。

#### 3.3.2 mainwindow.py — 主窗口

- **Dock 布局**（`mainwindow.py:75-112`）：左侧"交易"面板（TradingWidget），右侧行情/委托/活动/成交（活动与委托 tabify 叠放，`:114`），底部日志/资金/持仓。双击行情或持仓行 → `trading_widget.update_with_cell` 自动填单（`:118-119`）。
- **窗口状态持久化**：dock 建好先存 "default" 布局（`:116`），启动时恢复 "custom"（`:67`）；QSettings 存 `saveState()/saveGeometry()`（`:319-337`）。
- **功能菜单动态加载 app**（`:152-162`，本模块最关键的 20 行）：
  ```python
  for app in self.main_engine.get_all_apps():
      ui_module = import_module(app.app_module + ".ui")   # 动态导入外部包的 ui 子模块
      widget_class = getattr(ui_module, app.widget_name)  # 按类名字符串取 widget 类
  ```
  主窗口**不 import 任何具体应用**，只认 `BaseApp` 声明的字符串契约——这就是应用能在 UI 上"即插即用"的机制。`open_widget`（`:305-317`）按 app_name 缓存单例。
- **closeEvent**（`:276-303`）：确认 → app 窗口逐个 close → 各 monitor 保存列宽 → 存布局 → **最后才 `main_engine.close()`**（对应 §3.2.3 的关闭顺序）。

#### 3.3.3 widget.py — 控件体系（事件线程 → GUI 线程的唯一桥梁）

**`BaseMonitor`（`widget.py:264`）是全模块的枢纽**，声明式配置一个监控表：

```python
event_type: str = ""      # 订阅的事件类型（如 EVENT_TICK）
data_key: str = ""        # 行主键字段；空 = 追加式（日志/成交流水）
sorting: bool = False
headers: dict = {...}     # {字段: {"display": 列名, "cell": Cell类, "update": 是否刷新}}
signal = QtCore.Signal(Event)
```

**线程衔接的核心三行**（`register_event`，`widget.py:325-331`）：

```python
self.signal.connect(self.process_event)                      # GUI 线程内连接
self.event_engine.register(self.event_type, self.signal.emit)  # emit 被注册为事件 handler
```

事件引擎在自己的派发线程里调用 `signal.emit(event)`，Qt 的跨线程 signal-slot 自动走 Queued Connection 把事件投递进 GUI 线程队列——**整个平台只有这一种方式把数据送进 UI**，所有 monitor 复用同一模式。`process_event`（`:333-357`）：更新期间关排序（`:339`），按 `data_key` 决定新行插到第 0 行（`:359-381`）还是只刷新 `update:True` 的列（`:383-395`）。右键支持调列宽/导出 CSV，列宽经 QSettings 持久化（`:443-459`）。

**Monitor 家族**（全部只需声明 headers）：

| 类 | 行号 | 事件 | data_key | 特色 |
|---|---|---|---|---|
| `TickMonitor` | `:462` | EVENT_TICK | vt_symbol | 买卖1档着色 |
| `LogMonitor` | `:489` | EVENT_LOG | — | 追加式 |
| `TradeMonitor` | `:505` | EVENT_TRADE | — | 成交流水追加 |
| `OrderMonitor` | `:528` | EVENT_ORDER | vt_orderid | **双击撤单**（`:562-568`，从 cell 取 OrderData → create_cancel_request） |
| `PositionMonitor` | `:571` | EVENT_POSITION | vt_positionid | 盈亏着色 |
| `AccountMonitor` | `:593` | EVENT_ACCOUNT | vt_accountid | |
| `ActiveOrderMonitor` | `:1130` | 同 OrderMonitor | 同 | 重写 `process_event`：活动性变化只 `showRow/hideRow`，不删行（`:1135-1148`） |

**Cell 体系**：`BaseCell`（`:58`）存 `(显示文本, 原始业务对象)`，`get_data()` 供双击回填；`EnumCell`（`:99`）显示枚举 value；`DirectionCell`（`:118`）/`BidCell`/`AskCell`/`PnlCell`（`:169`）做涨跌配色（红涨绿跌）；`TimeCell`（`:193`）转本地时区格式化毫秒。

**TradingWidget 下单面板**（`:758-1127`）：同样用 `signal_tick` 桥接订阅 EVENT_TICK（`:926-931`）；`set_vt_symbol`（`:977`）查合约 → 填名称/切网关/`get_digits(pricetick)` 定小数位 → 发 `SubscribeRequest`；`process_tick_event`（`:933`）刷新五档与涨跌幅，勾选"价格跟随"时回填最新价；`send_order`（`:1051`）组装 `OrderRequest(reference="ManualTrading")` 走 MainEngine；`update_with_cell`（`:1097`）双击回填时对持仓**自动反向**（多仓填卖出平仓）。

**对话框**：`ConnectDialog`（`:654`）按网关 `default_setting` 动态生成表单（list→下拉框，密码字段 Password 模式），凭据回存 `connect_{gateway}.json`；`ContractManager`（`:1151`）拉取式合约查询（主动调 `get_all_contracts` 而非订阅事件）；`GlobalDialog`（`:1295`）编辑全局配置；`WechatWorker/WechatDialog`（`:1381/:1457`）扫码绑定微信推送（QThread + 四个信号跨线程回报二维码/等待/成功/失败）。

### 3.4 vnpy/chart — K 线图表

**定位**：基于 pyqtgraph 的**底层** K 线绘图构件库，供上层应用（如外部包 vnpy_chartwizard / vnpy_chart）组装使用。一站式封装 `CandleChart` 已外移到外部包 `vnpy_chart`，本仓库只保留三个核心类的手工组装方式，`__init__.py` 也只导出 `ChartWidget/CandleItem/VolumeItem`（`chart/__init__.py:9-13`）。标准用法看 `examples/candle_chart/run.py`：`add_plot`×2（先 candle 后 volume）→ `add_item`×2 → `add_cursor` → `update_history` + 实时 `update_bar`。

**阅读顺序与要点**（base → manager → item → axis → widget）：

- **base.py**：纯常量。配色 `UP=(255,75,75)` 红 / `DOWN=(0,255,255)` 青（国内红涨青跌）、`BAR_WIDTH=0.3`（K 线实体半宽，`base.py:16-19`）。旧版用固定宽度字符稳定 y 轴的机制已删除，现改为直接 `right_axis.setWidth(60)` 硬编码轴宽（`widget.py:109-111`），目的相同：防价格位数变化引起绘图区抖动。
- **manager.py — `BarManager`**（`manager.py:13`）：数据侧的三个关键设计：
  1. `_bars: dict[datetime, BarData]` 以 datetime 为 key 天然去重（`:22`）；
  2. **x 轴用整数索引而非时间戳**（datetime↔index 双向 map，`:23-24`）——避开非交易日/停牌造成的时间空洞把 K 线拉散；
  3. **实时刷新 = 同 key 覆盖**：`update_bar`（`:51-64`）新 datetime 分配新索引追加，已存在则整体替换 bar 对象且索引不动；任何变更后 `_clear_cache()` 失效价格/量值域缓存（`:166-171`），`get_price_range/get_volume_range`（`:102/:134`）按可见索引区间惰性求值并缓存。
- **item.py — 图形项**（性能设计的精华所在）：
  - `ChartItem`（`:16`）三级加速：**QPicture 缓存**（每根 bar 一张小图 + 可见区合成一张大图，`:29-30`）；**只画看得见的部分**（`setFlag(ItemUsesExtendedStyleOption)` 后 Qt 只把 `exposedRect` 传入 paint，`:47`）；**脏标志节流** `_to_update`（`:50`）——`paint()`（`:116-144`）仅当有脏标志、或可见区间变化、或无缓存时才重画，否则直接 `_item_picuture.play(painter)` 回放缓存。`update_bar` 只失效对应索引的单张缓存（`:96-106`，增量失效）。
  - `CandleItem`（`:178`）：涨=红笔黑刷**空心阳线**、跌=青笔青刷实心阴线（`:196-201`）；先影线后实体，`open==close` 画一字线（`:211-215`）。
  - `VolumeItem`（`:288`）：成交量柱跟随对应 K 线涨跌着色。
- **axis.py — `DatetimeAxis`**（`axis.py:14`）：`tickStrings`（`:30-53`）把 x 轴整数索引经 manager 反查 datetime；`dt.hour` 非零（日内线）输出 `日期\n时间` 双行，恰为零（日线）只输出日期。类名注意是 `Datetime` 不是 `DateTime`。
- **widget.py — `ChartWidget`**（`widget.py:25`）：多子图容器。
  - `add_plot`（`:73-123`）：底轴挂 `DatetimeAxis`；`setClipToView` + `setDownsampling("peak")`（大数据量不卡的关键）；**非首个 plot `setXLink` 到首个 plot** 实现 x 轴联动（`:113-116`），y 轴则由 `sigXRangeChanged → _update_y_range`（`:105`）按可见区间自适应。
  - `update_history`（`:167`）加载后跳最右；`update_bar`（`:181-194`）实时更新时**仅当用户停留在最右半屏内**（`_right_ix >= count - bar_count/2`）才自动跟随——回看历史时不被实时行情拽走。
  - 键盘左右平移一根、上下/滚轮按 1.2 倍缩放可见 bar 数（`:258-282`）。
  - `ChartCursor`（`:345-603`）：十字光标 + 轴上价格/时间标签 + 左上角 OHLC 信息（聚合各 item 的 `get_info_text`）。

### 3.5 vnpy/rpc — 跨进程 RPC

**定位**：基于 ZMQ 的跨进程通讯标准组件，用于分布式部署（行情/交易集中在一个服务进程，多个客户端进程本地跑策略和界面）。最小可运行示例：`examples/simple_rpc/`。

**common.py**（心跳契约）：恢复 Ctrl-C 默认行为让 `recv` 可被中断（`common.py:9`）；服务端每 `HEARTBEAT_INTERVAL=10` 秒广播心跳，客户端超 `HEARTBEAT_TOLERANCE=30` 秒未收到判定断线（`:12-14`）。

**服务端 `RpcServer`**（`server.py:16`，注意大小写非 RPCServer）——**双 socket 架构**：

- `REP` socket（请求-应答，同步 RPC）+ `PUB` socket（发布-订阅，单向推数据）（`:32/:35`）；`register(func)` 按函数名注册可远程调用的函数（`:141`）。
- `run()` 工作线程（`:95-130`）：`poll(1000)` 短轮询（而非永久阻塞，让 `stop()` 置位后最多 1 秒退出）→ 每轮 `check_heartbeat()` 到点就 `publish` 心跳（与请求处理同线程，`:147-158`）→ `recv_pyobj()` 解出 `(name, args, kwargs)` 查表执行，**成功回 `[True, result]`，异常回 `[False, traceback文本]`**（`:118-123`）。
- `publish(topic, data)`（`:132-139`）：**先 `pickle.dumps` 再 `send_multipart`**——序列化失败时不会发出半截 multipart 消息卡死 PUB socket（这是历史 bug 的修复点）。

**客户端 `RpcClient`**（`client.py:30`）：

- **属性式远程调用的核心是 `__getattr__` + `@lru_cache`**（`:59-93`）：访问任何未定义属性（如 `client.add`）都会生成同名远程调用闭包并缓存——用起来和本地方法一模一样。默认 30 秒超时；`_lock` 串行化 REQ 发送（REQ socket 不允许并发挂起请求）；失败统一抛 `RemoteException`（`:12`，携带服务端 traceback 文本）。
- SUB 线程 `run()`（`:138-166`）：以 `HEARTBEAT_TOLERANCE` 为窗口 poll，整窗无数据 → `on_disconnected()`（默认仅告警，子类可重写做重连）；收到消息按 topic 分流——心跳主题刷新时间戳，其余交给 `callback(topic, data)`。
- **`callback` 是待子类重写的抽象方法而非注册式 API**（`:168-172`）；`subscribe_topic(topic)`（`:174-181`）设置 SUB 前缀过滤，且会**自动补订心跳主题**——否则非空前缀会滤掉心跳导致断线检测失效（`:180-181`）。

**examples/client_server/ — 完整分布式形态**（依赖外部包 vnpy_rpcservice）：服务端 `run_server.py` 起完整 VeighNa Trader + CTP 网关并暴露为 RPC 服务；客户端 `run_client.py` 用 `RpcGateway` **替换真实网关**接入，本地照常跑 CTA 策略与界面——网关抽象（§3.2.4）使"本地进程 vs 远程进程"对上层完全透明，这是本框架插件化设计的最佳注脚。配套测试 `tests/test_rpc.py`。

### 3.6 vnpy/alpha — AI 量化研究（概览）

> 设计灵感来自微软 Qlib，约 4800 行，基于 **polars**（不是 pandas）+ numpy/scipy/sklearn/LightGBM/PyTorch（可选 extra `[alpha]`）。与交易核心（trader）**完全解耦**：不经过 EventEngine，是独立的离线研究流水线，仅在最后产出信号供策略层使用。本节按用户选定深度做架构级讲解；逐行精读时按 `lab → dataset → model → strategy` 顺序配合 `examples/alpha_research/` 的 notebook。

#### 3.6.1 目录结构与四大块

```
vnpy/alpha/
├── lab.py(505行)         AlphaLab：磁盘研究工作区（数据/模型/信号的存取中心）
├── dataset/              特征工程
│   ├── template.py(348)  AlphaDataset：特征/标签/处理器/分段的总装
│   ├── utility.py(291)   DataProxy + 字符串表达式求值引擎 + Segment 枚举
│   ├── processor.py(211) 预处理函数族（顶层函数，非类）
│   ├── cs_/ts_/math_/ta_function.py   三类算子库（cs=截面, ts=时序, ta=TALib）
│   ├── factor_performance.py(1166)    alphalens 风格因子检验 tear sheet
│   └── datasets/         alpha_158（Qlib 特征集）、alpha_101（WorldQuant 101）
├── model/
│   ├── template.py(34)   AlphaModel 抽象：fit / predict / detail
│   └── models/           lasso_model / lgb_model / mlp_model
└── strategy/
    ├── template.py(215)  AlphaStrategy：目标仓位 + 再平衡交易范式
    ├── backtesting.py(993) BacktestingEngine：逐日撮合 + 盯市结算
    └── strategies/equity_demo_strategy.py  截面选股示范
```

#### 3.6.2 AlphaLab（lab.py:26）——研究数据的单点管理

构造时在 lab 目录下创建 `daily/`、`minute/`（每合约一个 parquet）、`component/`（指数成分 shelve 库）、`dataset/`、`model/`（整对象 pickle）、`signal/`（parquet）与 `contract.json`（费率/乘数/最小变动，回测用）（`lab.py:29-56`）。

**两套读取路径是理解本模块的关键**：
- `load_bar_data`（`lab.py:103`）：还原为 `BarData` 对象列表，**不做任何变换**——专供回测引擎用**真实价格**撮合结算。
- `load_bar_df`（`lab.py:167`）：批量读成长表供因子计算，做三步规范化——时间前后外扩（给滚动窗口留历史，`:183-184`）、派生 `vwap`（`:221`）、**首日收盘归一**（所有价格除以首日收盘，截面可比，`:229-236`）、停牌日整行 0→NaN（`:239-245`）。

指数成分：`load_component_symbols` 取期间并集；`load_component_filters`（`lab.py:317`）把逐日成分快照反转为"每只股票在指数内的连续区间"，供 `prepare_data(filters=...)` 剔除不在成分内的样本——**防幸存者偏差**。

#### 3.6.3 AlphaDataset（dataset/template.py:31）——特征工程总装

- 构造时直接传入 TRAIN/VALID/TEST 三段日期（无独立 setup 方法，`template.py:52-56`）；`process_type="append"` 决定 learn 处理是在 infer 结果之上追加。
- `add_feature(name, expression=…, result=…)`（`:66`）：字符串表达式（惰性求值）或现成 DataFrame 二选一；`set_label`（`:83`）。
- `prepare_data`（`:98`）：把全部特征表达式 + label 打包，用 **spawn 进程池 imap 并行求值**（`:114-126`），再 join 预计算特征、做成分区间过滤，产出 `raw_df`。
- `process_data`（`:175`）：**infer 处理器 → `infer_df`（同时是训练与预测的输入形态）；learn 处理器 → `learn_df`（仅喂模型训练）**。这条 infer/learn 分工线是 Qlib 式防分布漂移的核心：如截面标准化放 infer（两侧一致），robust z-score 放 learn（只在训练窗拟合统计量，防未来函数）。
- 处理器（processor.py，全是顶层函数）：`process_drop_na(:13)` / `process_fill_na(:27)` / `process_cs_norm(:39，robust=中位数+MAD 或 zscore，按日 .over("datetime"))` / `process_replace_inf(:86，用该合约有限值均值替换)` / `process_ts_norm(:109，fit 窗内全局统计)` / `process_robust_zscore_norm(:162，fit 窗中位数/MAD + clip)` / `process_cs_rank_norm(:198，截面秩近似正态化)` / `process_drop_feature(:139)`。
- `fetch_raw/fetch_infer/fetch_learn(segment)`（`:191-216`）按段取数；`show_feature_performance/show_signal_performance`（`:218/:276`）转 pandas MultiIndex 后走 `factor_performance.py` 输出 IC/ICIR/分位收益/换手等完整 tear sheet。

#### 3.6.4 表达式引擎（dataset/utility.py）——字符串如何变成因子

这是 alpha 模块最巧的设计，三步看懂（`calculate_by_expression`，`utility.py:208-261`）：

1. **`DataProxy`（`:24`）是"单列特征代理"**：包住一个 `data` Series，重载了全套算术与比较运算符（`:61-205`），使 `close - open` 这类代数式直接成立；比较结果归一为 0/1。
2. 求值时把 df 中**除 datetime/vt_symbol 外的每一列**（open/high/low/close/volume/…/vwap 及已算出的特征列）以列名为变量名注入 `locals()`（`:247-255`），再叠加 `EXPRESSION_FUNCTIONS` 里 `register_functions([…])`（`:14-21`）注册的自定义算子，最后 `eval(expression, {}, d)`（`:258`）。
3. 算子库四个文件、按作用域分前缀：`cs_*`（按日截面 `.over("datetime")`，cs_function.py）、`ts_*`（按合约时序 `.over("vt_symbol")`，ts_function.py:14 起，底层用 `sliding_window_view` + numpy 向量化，`:340/:463` 两个滚动 helper）、`ta_*`（talib，ta_function.py:43）、无前缀逐元素数学（含 `quesval/quesval2` 三元条件，弥补 eval 里不便写 if，math_function.py:73/:97）。

内置因子集即纯声明式应用：`alpha_158.py` 用 29 族 × 5 窗口循环批量 `add_feature`，标签 `ts_delay(close,-3)/ts_delay(close,-1)-1`（**负 shift 即未来收益**，`alpha_158.py:136`）；`alpha_101.py` 手写 101 条 WorldQuant 公式，其中依赖行业中性化/市值字段的十余条未实现（注释保留）。

#### 3.6.5 模型层（model/）

`AlphaModel`（template.py:13）只有 `fit(dataset)` / `predict(dataset, segment)` / `detail()` 三个方法。**统一约定：fit 吃 `fetch_learn(TRAIN)+fetch_learn(VALID)`，predict 吃 `fetch_infer(segment)`**——三个实现（sklearn Lasso `lasso_model.py:17`、LightGBM `lgb_model.py:17`、PyTorch MLP `mlp_model.py:27`，含批训练/早停/学习率退火/噪声扰动法特征重要性）全部遵守，因此可以无缝换模型对比。

#### 3.6.6 策略与回测（strategy/）

- **AlphaStrategy**（template.py:19）的推荐范式是"**目标仓位 + 差额执行**"：`set_target(vt_symbol, target)` 只记账（`:137`），`execute_trading(bars, price_add)`（`:141`）统一 cancel_all 后逐合约算 `target - pos` 差额，以 `close*(1±price_add)` 挂限价单追价成交；另有 buy/sell/short/cover 四个直接下单接口（`:84-98`）。
- **BacktestingEngine**（backtesting.py:26）只依赖 `AlphaLab`。主循环（`:171`）逐时间戳：合成当期 `bars`（无行情但已上市的合约用昨收造"停牌 bar"，`:629-641`）→ `cross_order` 撮合上期挂单（多头 `委价>=bar.low` 且未触涨停 `round_to(pre_close*1.1, pricetick)`，空头对称；`fill_price="open"` 或 `"vwap"` 两种成交价，`:648-745`）→ `strategy.on_bars`（经 `get_signal` 取当期截面预测，`:747`）→ 收盘价更新。之后 `calculate_result`（`:192`）逐日盯市：`holding_pnl = start_pos×(close−pre_close)×size`，`trading_pnl` 逐笔，减双边手续费；`calculate_statistics`（`:252`）输出 Sharpe（相对无风险收益年化，`:351-355`）、最大回撤、收益回撤比等 24 项。
- **截面型 vs 时序型策略**：代码上没有类型拆分，差异在 `on_bars` 的信号来源——截面型跨标的比较 `get_signal()` 排名（`equity_demo_strategy.py:45-103`：top_k 选股 + 尾部淘汰 + 按资金比例定目标手数）；时序型只用单标的自身历史（本地示例 `examples/alpha_research/backtesting_demo_synthetic.py` 的双均线策略，可不注入信号）。

#### 3.6.7 端到端数据流（一图收尾）

```
采集: lab.save_bar_data/save_component_data/add_contract_setting
  ↓
准备: lab.load_bar_df（归一价格 + vwap + 停牌NaN） + load_component_filters（成分区间）
  ↓
特征: AlphaDataset.add_feature("表达式") → prepare_data（spawn 并行 eval + 成分过滤）
      → infer_processors → infer_df；learn_processors → learn_df
  ↓
模型: model.fit（learn, TRAIN+VALID）→ predict（infer, TEST）→ lab.save_signal（parquet）
  ↓
回测: BacktestingEngine（load_bar_data 真实价格）→ cross_order 撮合 → set_target 再平衡
      → 逐日盯市 → 绩效统计/图表
```

两个贯穿性的设计取舍，读代码时反复会碰到：
1. **双轨价格体系**：特征/信号用归一化价格（截面可比），回测用真实价格（资金/手续费正确）；信号是截面分数，归一不影响其排序语义。
2. **防未来函数三道闸**：label 用负 shift 取未来收益、成分区间过滤样本、learn 处理器只在训练窗拟合统计量。

---

## 四、外部插件生态与二次开发

### 4.1 四类插件与统一对接模式

| 插件族 | 抽象基类（本仓库） | 外部实现示例 | 加载方式 |
|---|---|---|---|
| 网关 gateway | `BaseGateway`（gateway.py） | vnpy_ctp / vnpy_ib / vnpy_xtp / vnpy_rohon … 30+ | 用户脚本显式 `main_engine.add_gateway(CtpGateway)` |
| 应用 app | `BaseApp`（app.py） | vnpy_ctastrategy / vnpy_spreadtrading / vnpy_optionmaster / vnpy_algotrading … | `main_engine.add_app(CtaStrategyApp)` |
| 数据库 database | `BaseDatabase`（database.py） | vnpy_sqlite / vnpy_mysql / vnpy_postgresql / vnpy_questdb / vnpy_mongodb … | 按 `SETTINGS["database.name"]` 自动 import |
| 数据服务 datafeed | `BaseDatafeed`（datafeed.py） | vnpy_rqdata / vnpy_xt / vnpy_tushare / vnpy_wind … | 按 `SETTINGS["datafeed.name"]` 自动 import |

模式统一为：**核心定义 ABC + 命名约定（`vnpy_xxx`）+ 按名动态 import + 模块级工厂**（gateway/app 是显式注册，database/datafeed 是配置驱动）。第三方扩展 = 新建独立 pip 包 + 实现基类 + 包名遵守约定，核心仓库零改动。

### 4.2 典型启动脚本（README "脚本运行"）

```python
from vnpy.event import EventEngine
from vnpy.trader.engine import MainEngine
from vnpy.trader.ui import MainWindow, create_qapp

from vnpy_ctp import CtpGateway
from vnpy_ctastrategy import CtaStrategyApp

def main():
    qapp = create_qapp()
    event_engine = EventEngine()
    main_engine = MainEngine(event_engine)
    main_engine.add_gateway(CtpGateway)      # 装网关
    main_engine.add_app(CtaStrategyApp)      # 装应用
    main_window = MainWindow(main_engine, event_engine)
    main_window.showMaximized()
    qapp.exec()
```

无 UI 的生产部署参考 `examples/no_ui/run.py`：父子双进程守护，父进程按交易时段（8:45-15:00、20:45-次日2:45）拉起/回收子进程，子进程内完成 连接CTP → init_engine → init/start_all_strategies 的标准启动序列。

### 4.3 更多文档入口

- `README.md`：完整网关/应用/数据库/数据服务清单（带 GitHub 链接）。
- `docs/community/`：各 app 使用文档（cta_strategy、spread_trading…）与基础设施说明（gateway.md、database.md、datafeed.md、alpha.md）。
- `docs/elite/`、`docs/fusion/`：商业版与期货公司合作版文档（了解生态分层即可）。

---

## 五、推荐阅读路线

按依赖顺序分五个阶段，每阶段都配了可运行的测试/示例来验证理解：

**阶段 0 · 全局（半天）**
通读本指南 §1-§2 + 跑通 `pytest tests/test_event.py tests/test_object.py`。建立"事件驱动 + 插件化"的心智模型。

**阶段 1 · 静态骨架（1 天）**
精读顺序：`constant.py` → `object.py`（重点 `__post_init__` 派生键）→ `event.py`（14 行）→ `app.py`（26 行）。
验证：`pytest tests/test_object.py`；在 REPL 里构造 `OrderRequest` 观察 `vt_symbol`。

**阶段 2 · 引擎核心（2 天）**
`event/engine.py`（逐行）→ `gateway.py`（重点 docstring 契约与双事件推送）→ `engine.py`（MainEngine 装配 → OmsEngine 缓存 → 其余三引擎浏览）。
验证：`pytest tests/test_event.py tests/test_engine.py`——test_engine 里的 `FakeGateway` 是"最小网关实现"的绝佳范本（`tests/test_engine.py:18-47`），读懂它等于读懂网关写法的一半。

**阶段 3 · 交易语义（2 天）**
`converter.py`（重点 SHFE/INE 特例与三个 convert 方法，对照 §3.2.5 的规则表）→ `utility.py` 的 `BarGenerator`/`ArrayManager`。
验证：`pytest tests/test_converter.py tests/test_utility.py`；手推一笔"上期所买平 5 手（今3昨5）"的拆单结果（答案在 `tests/test_engine.py:164-170`）。

**阶段 4 · 呈现与外围（1-2 天）**
`ui/qt.py` → `ui/mainwindow.py`（重点 :152-162 动态加载）→ `ui/widget.py`（重点 BaseMonitor 的 signal 桥接 :325-331，其余按需查）→ `chart/` → `rpc/`（对照 examples/simple_rpc 跑一遍）。

**阶段 5 · alpha 模块（按需，2-3 天）**
只在做 ML 策略研究时精读；顺序 lab → dataset（template/utility/processor）→ model → strategy，配合 `examples/alpha_research/` 的 notebook 与 `tests/test_alpha101.py`。

**贯穿性练习**：
1. 写一个只订阅 `EVENT_TICK + "rb2501.SHFE"` 的脚本，打印每笔 tick（10 行，验证双通道事件）。
2. 继承 `BaseGateway` 写一个随机行情假网关，把 tick/contract/account 全链路推起来（参考 tests/test_engine.py 的 FakeGateway）。
3. 用 `BarGenerator` 把假网关的 tick 合成 5 分钟 bar 并用 `ArrayManager` 算 SMA。

---

## 六、常见疑问与易踩的坑

1. **"为什么我 import vnpy 之后 cwd 变了？"** `MainEngine.__init__` 会 `os.chdir(TRADER_DIR)`（`engine.py:109`），所有后续相对路径都相对 `.vntrader/`。这也是 tests/conftest.py 要抢先 chdir 的原因。
2. **"处理器里能不能 sleep / 同步请求？"** 不能。事件处理器全在事件派发线程串行执行（§1.5），阻塞它会卡死整个平台的行情、UI 刷新和策略回调。
3. **"为什么委托发出去了但 convert 没拆平今平昨？"** `OffsetConverter` 要等该网关**第一个合约事件**到达才创建（`engine.py:478`）；合约没到齐前 convert 直通原样（`tests/test_engine.py:148-155`）。
4. **"网关推送的数据对象能不能改了再用？"** 不能。`BaseGateway` 契约要求推给 `on_xxx` 后不可变，网关内部缓存必须 `copy` 后再推（`gateway.py:66-70`），否则下游多个消费者会互相污染。
5. **"改了 vt_setting.json 为什么没生效？"** `SETTINGS` 在 import 时求值一次（`setting.py:43`），必须重启进程。
6. **"x 分钟 K 线为什么不支持 x=7？"** 分钟窗口要求 x 整除 60（`utility.py:179` docstring），判断式 `(minute+1) % window == 0`（`:315`）。
7. **"多账户同一个合约怎么区分？"** 一切以 `vt_*` 键为准：`vt_symbol = SYMBOL.EXCHANGE`，`vt_orderid = gateway_name.orderid`——不同网关实例（即不同账户）天然隔离。
8. **"上游文档/代码和本仓库对不上？"** 先 `git diff upstream/master -- <文件>` 看是否本地定制（清单见 §2.3），再下结论。
9. **"mypy 报错说缺第三方 stubs？"** 只有 polars/lightgbm/torch/hatchling/qrcode 被豁免（`pyproject.toml:116-124`），新引入的无类型依赖需要加 override 或自行处理。
