# 6.3 会话与投递 -- Session 管理、DM Pairing、消息投递与流式消费

> **定位**: 本节深入 Gateway 的会话管理、安全授权和消息投递三个子系统。从一条消息进入 Gateway 到响应送达用户，中间经历了会话查找/创建、DM 配对授权、Agent 调用、流式 edit-in-place、消息拆分与多格式投递等环节。我们逐一剖析这些环节的实现。

## 涉及的文件

| 文件 | 职责 | 行数参考 |
|------|------|---------|
| `gateway/session.py` | `SessionStore` / `SessionSource` / `SessionContext` / `build_session_key()` | 全文 |
| `gateway/pairing.py` | `PairingStore` -- DM 配对码授权 | 全文 |
| `gateway/delivery.py` | `DeliveryRouter` / `DeliveryTarget` -- 消息投递路由 | 全文 |
| `gateway/stream_consumer.py` | `GatewayStreamConsumer` -- 流式响应 edit-in-place | 全文 |
| `gateway/mirror.py` | `mirror_to_session()` -- 跨平台消息镜像 | 全文 |
| `gateway/channel_directory.py` | `build_channel_directory()` -- 频道目录缓存 | `file:60-80` |

---

## 1. Session 路由：从消息到会话键

当一条消息到达 Gateway 时，首先需要确定它属于哪个**会话（Session）**。会话键（session key）是一个确定性字符串，由 `build_session_key()` (`gateway/session.py:435`) 根据消息来源（`SessionSource`）构建。

### SessionSource: 消息来源描述

```python
# gateway/session.py:66-84
@dataclass
class SessionSource:
    platform: Platform          # telegram, discord, slack, ...
    chat_id: str                # 聊天 ID
    chat_name: Optional[str]    # 聊天名称
    chat_type: str              # "dm", "group", "channel", "thread"
    user_id: Optional[str]      # 发送者 ID
    user_name: Optional[str]    # 发送者名称
    thread_id: Optional[str]    # 论坛话题 / Discord Thread / Slack Thread
    chat_topic: Optional[str]   # 频道主题描述
    user_id_alt: Optional[str]  # Signal UUID (替代电话号码)
    chat_id_alt: Optional[str]  # Signal 群组内部 ID
```

### 会话键构建规则

`build_session_key()` 的规则根据聊天类型（DM vs Group）和线程模式差异化处理：

```mermaid
flowchart TD
    START[/"SessionSource"/]
    DM{chat_type == "dm"?}

    DM_THREAD{有 thread_id?}
    DM_CHAT{有 chat_id?}
    DM_FULL["agent:main:{platform}:dm:{chat_id}:{thread_id}"]
    DM_BASIC["agent:main:{platform}:dm:{chat_id}"]
    DM_THREAD_ONLY["agent:main:{platform}:dm:{thread_id}"]
    DM_BARE["agent:main:{platform}:dm"]

    GROUP_PARTS["agent:main:{platform}:{chat_type}"]
    ADD_CHAT["+chat_id"]
    ADD_THREAD["+thread_id"]
    ISOLATE{thread_sessions_per_user<br/>或无 thread_id?}
    ADD_USER["+user_id"]
    DONE["完整会话键"]

    START --> DM
    DM -->|是| DM_CHAT
    DM_CHAT -->|是| DM_THREAD
    DM_CHAT -->|否| DM_THREAD_ONLY
    DM_THREAD -->|是| DM_FULL
    DM_THREAD -->|否| DM_BASIC

    DM -->|否| GROUP_PARTS
    GROUP_PARTS --> ADD_CHAT
    ADD_CHAT --> ADD_THREAD
    ADD_THREAD --> ISOLATE
    ISOLATE -->|是| ADD_USER
    ISOLATE -->|否| DONE
    ADD_USER --> DONE
```

**设计洞察 -- 线程会话默认共享**: 当消息来自 Thread（Telegram Forum Topic, Discord Thread, Slack Thread）时，默认**不**按用户隔离会话。所有参与同一 Thread 的用户共享同一个 Agent 会话。这是符合直觉的 UX -- 一个讨论线程应该看到完整的上下文。如果需要每人独立会话，可以通过 `thread_sessions_per_user=True` 开启。

对应的代码逻辑 (`gateway/session.py:483-491`)：

```python
# 在 threads 中，默认共享会话
isolate_user = group_sessions_per_user
if source.thread_id and not thread_sessions_per_user:
    isolate_user = False

if isolate_user and participant_id:
    key_parts.append(str(participant_id))
```

---

## 2. SessionStore: 会话存储与过期

`SessionStore` (`gateway/session.py:494`) 管理会话的创建、查找、过期和重置。

### 存储架构

```mermaid
graph LR
    subgraph "内存层"
        ENTRIES["_entries: Dict<br/>session_key -> SessionEntry"]
    end

    subgraph "持久层"
        JSON["sessions.json<br/>会话索引 (session_key -> session_id)"]
        JSONL["*.jsonl<br/>会话转录 (legacy)"]
        SQLITE["SessionDB (SQLite)<br/>会话元数据 + 消息记录"]
    end

    ENTRIES -->|_save()| JSON
    ENTRIES -->|append_to_transcript()| JSONL
    ENTRIES -->|append_to_transcript()| SQLITE
```

系统同时写入 JSONL 和 SQLite，加载时取两者中**消息数更多**的那个 (`gateway/session.py:1044`)。这保证了从 JSONL 迁移到 SQLite 的过渡期内不会丢失历史消息。

### SessionEntry: 会话元数据

```python
# gateway/session.py:327-369 (关键字段)
@dataclass
class SessionEntry:
    session_key: str
    session_id: str
    created_at: datetime
    updated_at: datetime
    origin: Optional[SessionSource]    # 投递路由用

    # Token 跟踪
    input_tokens: int = 0
    output_tokens: int = 0
    estimated_cost_usd: float = 0.0

    # 过期重置标记
    was_auto_reset: bool = False
    auto_reset_reason: Optional[str] = None  # "idle" 或 "daily"
    memory_flushed: bool = False
    suspended: bool = False
```

### 会话重置策略

`SessionResetPolicy` 支持四种模式：

| 模式 | 行为 |
|------|------|
| `none` | 永不自动重置 |
| `idle` | 空闲超过 N 分钟后重置 |
| `daily` | 每天指定时间重置 |
| `both` | idle + daily，任一触发即重置 |

重置前，Gateway 会触发 `_flush_memories_for_session()` (`gateway/run.py:700`) -- 创建一个临时 AIAgent 实例，让它审查即将丢失的对话历史，将重要信息保存到 Memory 和 Skills。

---

## 3. DM Pairing: 安全授权机制

`PairingStore` (`gateway/pairing.py:75`) 实现了基于一次性配对码的用户授权。当未知用户首次发消息时，不是静态 allowlist 校验，而是生成配对码让 bot 拥有者通过 CLI 审批。

### 配对流程

```mermaid
sequenceDiagram
    participant User as 未知用户
    participant Bot as Hermes Bot
    participant Store as PairingStore
    participant Owner as Bot 拥有者 (CLI)

    User->>Bot: "Hello" (首次消息)
    Bot->>Store: is_approved("telegram", user_id)?
    Store-->>Bot: False
    Bot->>Store: generate_code("telegram", user_id, user_name)
    Store-->>Bot: "K7X9MNTW"
    Bot->>User: "Please share this code with the bot owner: K7X9MNTW"

    Owner->>Store: approve_code("telegram", "K7X9MNTW")
    Store->>Store: _approve_user(platform, user_id)
    Store-->>Owner: {user_id, user_name}

    User->>Bot: (后续消息)
    Bot->>Store: is_approved("telegram", user_id)?
    Store-->>Bot: True
    Bot->>Bot: 正常处理
```

### 安全特性

基于 OWASP + NIST SP 800-63-4 指南 (`gateway/pairing.py:9-17`)：

| 特性 | 实现 |
|------|------|
| **配对码强度** | 8 字符，32 字符无歧义字母表（去除 0/O, 1/I），`secrets.choice()` |
| **时效性** | 1 小时过期 (`CODE_TTL_SECONDS = 3600`) |
| **频率限制** | 同一用户每 10 分钟最多 1 次请求 |
| **平台上限** | 每个平台最多 3 个 pending 码 |
| **暴力防护** | 5 次失败审批后锁定 1 小时 |
| **文件权限** | `chmod 0600` 保护所有数据文件 |
| **原子写入** | `_secure_write()` 使用 tempfile + rename 防止部分写入 |

```python
# gateway/pairing.py:33-34
# 无歧义字母表 -- 排除 0/O 和 1/I 避免混淆
ALPHABET = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789"
CODE_LENGTH = 8
```

---

## 4. 消息投递路由

### DeliveryTarget: 投递目标解析

`DeliveryTarget.parse()` (`gateway/delivery.py:46`) 将字符串格式的目标解析为结构化对象：

| 字符串格式 | 含义 |
|-----------|------|
| `"origin"` | 回到消息来源（如 Telegram DM） |
| `"local"` | 保存到 `~/.hermes/cron/output/` |
| `"telegram"` | 使用 Telegram Home Channel |
| `"telegram:123456"` | 指定 Telegram chat ID |
| `"telegram:123456:789"` | 指定 Telegram chat + thread |

### DeliveryRouter: 投递分发

```python
# gateway/delivery.py:107-167
class DeliveryRouter:
    async def deliver(self, content, targets, job_id=None, ...):
        for target in targets:
            if target.platform == Platform.LOCAL:
                result = self._deliver_local(content, job_id, ...)
            else:
                result = await self._deliver_to_platform(target, content, ...)
```

平台投递时包含长度保护：超过 4000 字符的 cron 输出会被截断，完整内容保存到本地文件，用户收到截断版 + 文件路径。

---

## 5. 流式消费: GatewayStreamConsumer

`GatewayStreamConsumer` (`gateway/stream_consumer.py:48`) 是 Gateway 实现"打字机效果"的关键组件。它桥接了同步的 Agent 回调和异步的平台投递。

### 架构

```mermaid
graph LR
    subgraph "Worker Thread (同步)"
        AGENT["AIAgent<br/>run_conversation()"]
        DELTA["stream_delta_callback(text)"]
    end

    subgraph "Thread-Safe Bridge"
        QUEUE["queue.Queue"]
    end

    subgraph "Event Loop (异步)"
        CONSUMER["GatewayStreamConsumer.run()"]
        EDIT["adapter.edit_message()"]
        SEND["adapter.send()"]
    end

    AGENT -->|"on_delta(text)"| DELTA
    DELTA -->|"put()"| QUEUE
    QUEUE -->|"get_nowait()"| CONSUMER
    CONSUMER -->|"首条消息"| SEND
    CONSUMER -->|"后续更新"| EDIT
```

### 工作流程

1. Agent 的 `stream_delta_callback` 在 worker 线程中同步调用 `consumer.on_delta(text)`
2. `on_delta()` 将文本片段放入 `queue.Queue`（线程安全）
3. 异步的 `consumer.run()` 任务从队列取出片段，累积到 `_accumulated` 缓冲区
4. 当缓冲区达到阈值（40 字符）且距上次编辑超过间隔（1 秒），调用 `adapter.edit_message()` 更新消息
5. 流结束时（`consumer.finish()`），发送最终完整文本

### 容错机制

```python
# gateway/stream_consumer.py:62-66
_MAX_FLOOD_STRIKES = 3  # 连续 3 次 flood-control 失败后永久禁用 progressive edit
```

| 情况 | 处理 |
|------|------|
| `edit_message()` 返回 `success=False` | 标记 `_edit_supported = False`，后续只在最终发送新消息 |
| Flood control (429) | `_flood_strikes += 1`，退避间隔翻倍。3 次后永久禁用 |
| 平台不支持 edit | 首次 edit 失败后降级为最终一次 send |
| `_NEW_SEGMENT` 标记 | Tool 边界信号 -- 结束当前消息，下一段文本开始新消息 |

**设计洞察 -- Edit Transport 的普适性**: 流式投递采用"先 send 初始消息，后 edit 更新内容"的策略。这不是 Telegram 独有的 -- Discord 和 Slack 都支持 `edit_message`，使其成为跨平台通用的流式显示方案。只有不支持 edit 的平台（如 SMS、Email）会降级为一次性 send。

---

## 6. 动态系统提示注入

`build_session_context_prompt()` (`gateway/session.py:186`) 将会话上下文注入 Agent 的 system prompt，让 Agent "知道"自己在哪里运行：

```markdown
## Current Session Context

**Source:** Telegram (DM with Alice)
**User:** Alice
**Connected Platforms:** local (files on this machine), telegram: Connected, discord: Connected
**Home Channels (default destinations):**
  - telegram: My Home Channel (ID: -1001234567890)

**Delivery options for scheduled tasks:**
- `"origin"` -> Back to this chat (My Home Channel)
- `"local"` -> Save to local files only (~/.hermes/cron/output/)
- `"telegram"` -> Home channel (My Home Channel)
```

这段文本会随着每次消息更新（不同用户、不同平台、不同频道），让 Agent 在处理 cron 任务投递、跨平台消息发送等场景时有正确的上下文。

### PII 脱敏

当 `redact_pii=True` 且平台在安全列表中（WhatsApp, Signal, Telegram, BlueBubbles）时，用户 ID 和聊天 ID 会被哈希处理：

```python
# gateway/session.py:34-54
def _hash_sender_id(value: str) -> str:
    return f"user_{hashlib.sha256(value.encode()).hexdigest()[:12]}"

def _hash_chat_id(value: str) -> str:
    # 保留平台前缀: "telegram:12345" -> "telegram:<hash>"
    colon = value.find(":")
    if colon > 0:
        return f"{value[:colon]}:{_hash_id(value[colon + 1:])}"
    return _hash_id(value)
```

Discord 被排除在脱敏名单外，因为 Discord 的 mention 语法 (`<@user_id>`) 需要真实 ID。

---

## 7. 跨平台消息镜像

`mirror_to_session()` (`gateway/mirror.py:25`) 解决了一个特殊场景：当通过 `send_message` 工具或 cron 投递消息到另一个平台的会话时，接收端的 Agent 需要知道这条消息的存在，否则后续对话会缺少上下文。

```python
# gateway/mirror.py:25-60
def mirror_to_session(platform, chat_id, message_text, source_label="cli"):
    """将投递消息追加到目标会话的转录中"""
    session_id = _find_session_id(platform, chat_id)
    mirror_msg = {
        "role": "assistant",
        "content": message_text,
        "mirror": True,
        "mirror_source": source_label,
    }
    _append_to_jsonl(session_id, mirror_msg)
    _append_to_sqlite(session_id, mirror_msg)
```

镜像记录标记为 `"mirror": True`，Agent 可以区分自己生成的回复和从其他平台镜像过来的消息。

---

## 8. 频道目录

`build_channel_directory()` (`gateway/channel_directory.py:60`) 在 Gateway 启动时和每 5 分钟刷新一次，构建可达频道/联系人的 JSON 缓存（`~/.hermes/channel_directory.json`）。`send_message` 工具通过读取此文件来解析人类友好的频道名称（如 `#general`）到数字 ID。对于不支持频道枚举的平台（如 Telegram、WhatsApp），频道目录从 `sessions.json` 的 `origin` 字段中提取历史聊天信息。

---

## 端到端数据流总结

```mermaid
sequenceDiagram
    participant User as 用户 (Telegram)
    participant TG as TelegramAdapter
    participant Base as BasePlatformAdapter
    participant GR as GatewayRunner
    participant PS as PairingStore
    participant SS as SessionStore
    participant Agent as AIAgent
    participant SC as StreamConsumer

    User->>TG: 发送消息
    TG->>TG: 转换为 MessageEvent
    TG->>Base: handle_message(event)
    Base->>Base: build_session_key(source)
    Base->>Base: 检查 _active_sessions
    Base->>Base: 创建后台 Task

    Base->>GR: _handle_message(event)
    GR->>PS: is_approved(platform, user_id)?
    PS-->>GR: True
    GR->>SS: get_or_create_session(source)
    SS-->>GR: SessionEntry

    GR->>Agent: run_conversation(message, history)
    Agent->>SC: on_delta(text) (流式)
    SC->>TG: send() -> edit_message() (渐进更新)
    Agent-->>GR: final_response

    GR-->>Base: response
    Base->>Base: extract_images() + extract_media()
    Base->>TG: send_with_retry(text)
    Base->>TG: send_image(url, caption)
    TG->>User: 最终响应
```

---

## 小结

| 设计维度 | 选择 | 原因 |
|---------|------|------|
| 会话键 | 确定性字符串构建 | 无需中心化 ID 分配，幂等可重放 |
| 线程会话 | 默认共享，可选隔离 | 符合自然对话 UX |
| 安全授权 | 配对码 + 多层限流 | 优于静态 allowlist，无需提前知道用户 ID |
| 流式投递 | edit-in-place + 降级 | 跨平台通用，自动容错 |
| 存储过渡 | SQLite + JSONL 双写 | 平滑迁移，零数据丢失 |
| 上下文注入 | 动态 system prompt | Agent 感知运行环境，正确路由投递 |

---

| 上一篇 | 下一篇 |
|--------|--------|
| [6.2 平台适配器](./62-platform-adapters.md) | [c07 终端环境](../c07-terminal-environments/README.md) |
