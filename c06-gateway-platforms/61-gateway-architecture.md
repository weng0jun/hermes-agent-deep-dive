# 6.1 Gateway 架构 -- GatewayRunner 与平台生命周期

> **定位**: 本节剖析 Gateway 的核心控制器 `GatewayRunner`，回答一个关键架构问题 -- 一个单进程如何启动、连接、管理 20 个消息平台适配器，并在运行时处理断连重试、优雅关闭和热重启？

## 涉及的文件

| 文件 | 职责 | 行数参考 |
|------|------|---------|
| `gateway/run.py` | `GatewayRunner` -- 网关主控制器 | 全文 |
| `gateway/config.py` | `GatewayConfig` / `Platform` 枚举 / `PlatformConfig` | 配置加载 |
| `gateway/hooks.py` | `HookRegistry` -- 事件钩子发现与分发 | `file:44-140` |
| `gateway/channel_directory.py` | Channel Directory -- 频道目录缓存 | `file:60-80` |
| `gateway/restart.py` | 热重启常量与 drain timeout 解析 | 常量定义 |

---

## 1. 单进程多平台架构

Gateway 采用 **单进程、单事件循环、多适配器** 架构。这不是微服务拆分 -- 所有 20 个平台适配器运行在同一个 `asyncio` 事件循环中，共享同一个 `SessionStore`、`DeliveryRouter` 和 `PairingStore`。

```mermaid
graph TB
    subgraph "GatewayRunner 单进程"
        Runner["GatewayRunner<br/>gateway/run.py:512"]

        subgraph "核心服务"
            SS["SessionStore<br/>会话管理"]
            DR["DeliveryRouter<br/>消息投递"]
            PS["PairingStore<br/>DM 配对"]
            HR["HookRegistry<br/>事件钩子"]
            AC["Agent Cache<br/>AIAgent 缓存"]
        end

        subgraph "平台适配器层"
            TG["Telegram"]
            DC["Discord"]
            SL["Slack"]
            WA["WhatsApp"]
            SIG["Signal"]
            FS["飞书"]
            DT["钉钉"]
            WC["企业微信"]
            MORE["... +12 个"]
        end
    end

    subgraph "外部系统"
        LLM["LLM API<br/>(Anthropic / OpenAI / ...)"]
        DB["SQLite<br/>SessionDB"]
        FS_DISK["~/.hermes/<br/>sessions / pairing / hooks"]
    end

    Runner --> SS
    Runner --> DR
    Runner --> PS
    Runner --> HR
    Runner --> AC
    Runner -->|"_handle_message()"| LLM
    SS --> DB
    SS --> FS_DISK
    PS --> FS_DISK

    TG -->|MessageEvent| Runner
    DC -->|MessageEvent| Runner
    SL -->|MessageEvent| Runner
    WA -->|MessageEvent| Runner
    SIG -->|MessageEvent| Runner
    FS -->|MessageEvent| Runner
    DT -->|MessageEvent| Runner
    WC -->|MessageEvent| Runner
    MORE -->|MessageEvent| Runner
```

**设计洞察 -- 为什么是单进程？** 多进程架构看似更"可扩展"，但对于 Hermes Agent 这类个人部署的 AI Agent，单进程有三个关键优势：(1) 所有适配器共享同一个 `SessionStore`，跨平台会话路由零成本；(2) `AIAgent` 实例缓存在 `_agent_cache` 字典中，保留 prompt caching 提升性能、降低 API 费用；(3) 部署极简 -- `hermes gateway` 一条命令启动全部平台，无需编排多个进程。

---

## 2. GatewayRunner 初始化

`GatewayRunner.__init__()` (`gateway/run.py:534`) 构建了网关运行所需的全部内部状态：

```python
# gateway/run.py:534-636 (关键字段摘要)
class GatewayRunner:
    def __init__(self, config=None):
        self.config = config or load_gateway_config()
        self.adapters: Dict[Platform, BasePlatformAdapter] = {}

        # 核心服务
        self.session_store = SessionStore(...)
        self.delivery_router = DeliveryRouter(self.config)
        self.pairing_store = PairingStore()
        self.hooks = HookRegistry()

        # Agent 生命周期
        self._running_agents: Dict[str, Any] = {}         # session_key -> AIAgent
        self._agent_cache: Dict[str, tuple] = {}           # session_key -> (AIAgent, config_sig)
        self._session_model_overrides: Dict[str, Dict] = {}  # /model 命令覆盖

        # 平台容错
        self._failed_platforms: Dict[Platform, Dict] = {}   # 断连重试队列

        # 配置桥接
        self._prefill_messages = self._load_prefill_messages()
        self._reasoning_config = self._load_reasoning_config()
        self._busy_input_mode = self._load_busy_input_mode()
```

值得注意的是 `_agent_cache` 的作用：没有它，每条消息都会创建新的 `AIAgent` 实例，重建 system prompt（包含 memory 和 skills），**破坏 prompt caching**，导致 Anthropic 等支持 prompt caching 的提供商上 API 费用增加约 10 倍。缓存让相同会话的后续消息复用已有的 AIAgent 实例及其已缓存的 prompt 前缀。

---

## 3. 启动流程

`GatewayRunner.start()` (`gateway/run.py:1467`) 是整个 Gateway 的启动入口。流程分为 6 个阶段：

```mermaid
sequenceDiagram
    participant CLI as hermes gateway
    participant GR as GatewayRunner
    participant HR as HookRegistry
    participant PR as ProcessRegistry
    participant SS as SessionStore
    participant Adapter as PlatformAdapter

    CLI->>GR: start()
    GR->>HR: discover_and_load()
    Note right of HR: 扫描 ~/.hermes/hooks/
    GR->>PR: recover_from_checkpoint()
    Note right of PR: 恢复崩溃遗留的后台进程
    GR->>SS: suspend_recently_active()
    Note right of SS: 挂起上次在途会话

    loop 每个 enabled 平台
        GR->>GR: _create_adapter(platform, config)
        GR->>Adapter: set_message_handler(_handle_message)
        GR->>Adapter: connect()
        alt 连接成功
            Adapter-->>GR: True
            GR->>GR: adapters[platform] = adapter
        else 连接失败
            Adapter-->>GR: False
            GR->>GR: _failed_platforms[platform] = retry_info
        end
    end

    GR->>GR: 启动后台任务: 频道目录刷新 + 断连重试 + 会话过期监控
    GR->>HR: emit("gateway:startup", context)
```

### 阶段 1: 环境与配置桥接

`gateway/run.py` 的模块级代码（前 230 行）完成了大量的环境准备工作：

- **SSL 证书自动检测** (`_ensure_ssl_certs`, `file:36-72`) -- 适配 NixOS 等非标准系统
- **dotenv 加载** -- `~/.hermes/.env` 优先于 shell 环境变量
- **config.yaml 桥接** -- 将 `terminal.*`、`agent.*`、`auxiliary.*` 配置项展开为环境变量，让下游模块通过 `os.getenv()` 统一读取
- **安全设置** -- 强制 `HERMES_EXEC_ASK=1`（消息平台上的危险命令需要审批）

### 阶段 2: 钩子发现

`HookRegistry.discover_and_load()` (`gateway/hooks.py:69`) 扫描 `~/.hermes/hooks/` 目录，加载每个钩子的 `HOOK.yaml`（事件清单）和 `handler.py`（处理函数）。内建的 `boot-md` 钩子在 `gateway:startup` 事件触发时执行 `~/.hermes/BOOT.md` 中定义的启动任务。

钩子系统支持的事件包括：

| 事件 | 触发时机 |
|------|---------|
| `gateway:startup` | Gateway 进程启动 |
| `session:start` | 新会话创建 |
| `session:end` | 会话结束（/new, /reset） |
| `agent:start` | Agent 开始处理消息 |
| `agent:step` | 工具调用循环的每一步 |
| `agent:end` | Agent 处理完成 |
| `command:*` | 任意斜杠命令执行 |

### 阶段 3: 崩溃恢复与会话挂起

两步防御确保上次非正常退出不会导致无限恢复循环：

1. `process_registry.recover_from_checkpoint()` -- 恢复后台进程（如长时间运行的 shell 命令）
2. `session_store.suspend_recently_active()` -- 标记最近 120 秒内活跃的会话为 `suspended`，下次消息到来时自动 reset，避免 stuck session 被盲目 resume（#7536）

如果上次是优雅关闭（`~/.hermes/.clean_shutdown` 标记存在），跳过会话挂起。

### 阶段 4: 适配器创建与连接

`_create_adapter()` (`gateway/run.py:2111`) 是一个平台工厂方法，通过 `Platform` 枚举值分发到具体的适配器类：

```python
# gateway/run.py:2127-2210 (简化)
def _create_adapter(self, platform, config):
    if platform == Platform.TELEGRAM:
        from gateway.platforms.telegram import TelegramAdapter
        return TelegramAdapter(config)
    elif platform == Platform.DISCORD:
        from gateway.platforms.discord import DiscordAdapter
        return DiscordAdapter(config)
    elif platform == Platform.FEISHU:
        from gateway.platforms.feishu import FeishuAdapter
        return FeishuAdapter(config)
    # ... 17 个 elif 分支
```

每个适配器创建后，Gateway 注入四个回调：

| 方法 | 作用 |
|------|------|
| `set_message_handler(_handle_message)` | 收到消息时的处理函数 |
| `set_fatal_error_handler(...)` | 运行时致命错误（如 token 失效）回调 |
| `set_session_store(session_store)` | 注入会话存储引用 |
| `set_busy_session_handler(...)` | 会话繁忙时的消息处理策略 |

### 阶段 5: 断连重试

连接失败的平台不会被直接放弃，而是进入 `_failed_platforms` 字典，后台任务以指数退避策略（30 秒起步）定期重试。运行时 adapter 崩溃（如网络断连）同样通过 `_handle_adapter_fatal_error()` (`gateway/run.py:952`) 进入重试队列。

### 阶段 6: 后台服务

启动完成后，Gateway 启动若干后台 asyncio 任务：

- **频道目录刷新** -- 每 5 分钟重建 `channel_directory.json`，供 `send_message` 工具使用
- **断连平台重试** -- 轮询 `_failed_platforms`，尝试重新连接
- **会话过期监控** -- 按照 `SessionResetPolicy` 检测过期会话并触发 memory flush

---

## 4. 消息处理链

当平台适配器收到一条消息时，整个处理链如下：

```mermaid
sequenceDiagram
    participant Platform as 平台 (Telegram/Discord/...)
    participant Adapter as BasePlatformAdapter
    participant GR as GatewayRunner._handle_message()
    participant SS as SessionStore
    participant Agent as AIAgent

    Platform->>Adapter: 原始消息
    Adapter->>Adapter: 转换为 MessageEvent
    Adapter->>Adapter: handle_message(event)
    Note right of Adapter: 检查 _active_sessions<br/>中断 / 排队 / 新建
    Adapter->>Adapter: _process_message_background(event, session_key)
    Adapter->>Adapter: _keep_typing(chat_id)

    Adapter->>GR: _message_handler(event)
    GR->>GR: 权限检查 (allowlist / pairing)
    GR->>GR: 斜杠命令分发 (/new, /reset, /model, ...)
    GR->>SS: get_or_create_session(source)
    GR->>GR: 从 _agent_cache 获取或创建 AIAgent
    GR->>Agent: run_conversation(user_message, history)
    Agent-->>GR: response
    GR-->>Adapter: response string

    Adapter->>Adapter: extract_images() + extract_media()
    Adapter->>Platform: send() / send_image() / send_voice()
```

**设计洞察 -- 基座类承担投递编排**: 消息投递的编排逻辑（拆分长消息、提取图片/音频/视频、路由到正确的 send 方法）不在 `GatewayRunner` 中，而在 `BasePlatformAdapter._process_message_background()` (`gateway/platforms/base.py:1593`)。这意味着所有 20 个平台共享同一套投递逻辑，而每个平台只需实现自己的 `send()`, `send_image()`, `send_voice()` 等原子操作。这是一种 **Template Method** 模式 -- 基类定义算法骨架，子类实现可变步骤。

---

## 5. Agent 实例缓存

`_agent_cache` (`gateway/run.py:583`) 是 Gateway 性能优化的关键数据结构：

```python
# 缓存结构: session_key -> (AIAgent, config_signature_str)
self._agent_cache: Dict[str, tuple] = {}
```

缓存策略：

1. **命中条件** -- session_key 存在且 config_signature 匹配（模型、provider、system prompt 等未变化）
2. **失效条件** -- `/model` 命令改变了运行时参数、memory 文件更新、skills 变化
3. **收益** -- Anthropic Claude 支持 prompt caching，缓存 AIAgent 实例意味着 system prompt 的前缀只需传输一次，后续轮次命中缓存后 token 费用大幅降低

---

## 6. 优雅关闭与热重启

Gateway 支持两种停止方式：

### 优雅关闭（Graceful Shutdown）

收到 SIGTERM/SIGINT 后：

1. 设置 `_draining = True`，拒绝新消息
2. 等待所有 `_running_agents` 完成（受 `_restart_drain_timeout` 约束）
3. 调用每个适配器的 `cancel_background_tasks()` 和 `disconnect()`
4. 写入 `~/.hermes/.clean_shutdown` 标记，下次启动时跳过会话挂起
5. 以退出码 0 退出

### 热重启（Hot Restart）

`/restart` 命令或 `hermes gateway restart` 触发：

1. 设置 `_restart_requested = True`
2. 以特定退出码 `GATEWAY_SERVICE_RESTART_EXIT_CODE` 退出
3. 外部 systemd/supervisor 检测到特定退出码后重新启动进程
4. 因为有 `.clean_shutdown` 标记，新进程不会挂起正常会话

---

## 7. 配置桥接机制

Gateway 的配置来源和优先级：

```
优先级从高到低:
1. 环境变量 (os.environ)
2. ~/.hermes/.env (dotenv)
3. ~/.hermes/config.yaml (结构化配置)
4. 代码默认值
```

`config.yaml` 中的嵌套配置通过桥接机制展开为环境变量：

| config.yaml 路径 | 环境变量 |
|------------------|---------|
| `terminal.backend` | `TERMINAL_ENV` |
| `terminal.cwd` | `TERMINAL_CWD` |
| `agent.max_turns` | `HERMES_MAX_ITERATIONS` |
| `agent.gateway_timeout` | `HERMES_AGENT_TIMEOUT` |
| `auxiliary.vision.model` | `AUXILIARY_VISION_MODEL` |

这种设计让下游模块（AIAgent、Terminal 等）无需知道 config.yaml 的存在，只通过 `os.getenv()` 读取配置。

---

## 小结

| 设计维度 | 选择 | 原因 |
|---------|------|------|
| 进程模型 | 单进程 + asyncio | 共享状态零成本，部署极简 |
| 适配器注册 | 工厂方法 + 延迟 import | 未安装的平台 SDK 不影响启动 |
| Agent 生命周期 | 缓存复用 + config 签名 | 保持 prompt caching，降低 API 费用 |
| 容错策略 | 断连重试 + 会话挂起 | 网络闪断自动恢复，卡死会话自动 reset |
| 配置分发 | config.yaml 桥接环境变量 | 下游模块解耦，无需感知 YAML |

---

| 上一篇 | 下一篇 |
|--------|--------|
| [c05 记忆与上下文](../c05-memory-context/README.md) | [6.2 平台适配器](./62-platform-adapters.md) |
