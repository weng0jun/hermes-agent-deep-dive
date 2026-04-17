# 0.5 网关与平台概览 -- Gateway & Platforms Overview

> **定位**: 本节回答一个核心架构问题 -- 一个 Gateway 进程如何同时服务 20 个消息平台？我们从 `GatewayRunner` 的启动流程出发，剖析 `BasePlatformAdapter` 抽象层的设计，走读会话路由与 DM 配对安全机制，最终建立对整个消息网关子系统的全局认知。

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `gateway/run.py` | `GatewayRunner` -- 网关主控制器，管理所有适配器的生命周期 |
| `gateway/platforms/base.py` | `BasePlatformAdapter` -- 20 个平台的抽象基类 |
| `gateway/session.py` | `SessionStore` / `SessionSource` -- 会话存储与路由键构建 |
| `gateway/delivery.py` | `DeliveryRouter` -- 消息投递路由（origin / local / platform:chat_id） |
| `gateway/pairing.py` | `PairingStore` -- DM 配对码授权机制 |
| `gateway/hooks.py` | `HookRegistry` -- 生命周期事件钩子系统 |
| `gateway/stream_consumer.py` | `GatewayStreamConsumer` -- 流式响应的 edit-in-place 投递 |
| `gateway/platforms/*.py` | 20 个具体平台适配器实现 |

---

## 1. 架构总览：单进程多平台

Gateway 采用**单进程、多适配器**架构。一个 `GatewayRunner` 实例在单个 asyncio 事件循环中并发驱动所有已配置的平台适配器：

```mermaid
graph TB
    subgraph "GatewayRunner (单进程)"
        Runner["GatewayRunner<br/>gateway/run.py"]
        SS["SessionStore<br/>会话管理"]
        DR["DeliveryRouter<br/>消息投递"]
        PS["PairingStore<br/>DM 配对"]
        HR["HookRegistry<br/>事件钩子"]
    end

    subgraph "Platform Adapters"
        TG["TelegramAdapter"]
        DC["DiscordAdapter"]
        SL["SlackAdapter"]
        WA["WhatsAppAdapter"]
        SIG["SignalAdapter"]
        FS["FeishuAdapter"]
        DT["DingTalkAdapter"]
        WC["WeComAdapter"]
        MORE["... 其他 12 个"]
    end

    subgraph "Agent Layer"
        Agent["AIAgent<br/>run_agent.py"]
    end

    Runner -->|set_message_handler| TG
    Runner -->|set_message_handler| DC
    Runner -->|set_message_handler| SL
    Runner -->|set_message_handler| WA
    Runner -->|set_message_handler| SIG
    Runner -->|set_message_handler| FS
    Runner -->|set_message_handler| DT
    Runner -->|set_message_handler| WC
    Runner -->|set_message_handler| MORE

    TG -->|MessageEvent| Runner
    DC -->|MessageEvent| Runner
    SL -->|MessageEvent| Runner

    Runner --> SS
    Runner --> DR
    Runner --> PS
    Runner --> HR
    Runner -->|"_handle_message()"| Agent
```

**启动流程**（`GatewayRunner.start()`）：

1. 加载 `~/.hermes/config.yaml` 和 `.env`，将配置桥接到环境变量
2. 发现并加载 `~/.hermes/hooks/` 中的事件钩子
3. 恢复上次崩溃遗留的后台进程（checkpoint recovery）
4. 挂起上次非正常退出时仍在运行的会话（防止无限恢复循环）
5. 遍历 `config.platforms`，为每个 `enabled` 平台调用 `_create_adapter()` 创建适配器
6. 为每个适配器注入 `_handle_message` 回调，然后调用 `adapter.connect()`
7. 连接失败的平台进入 `_failed_platforms` 字典，后台任务定期重试

---

## 2. BasePlatformAdapter：抽象层设计

`BasePlatformAdapter`（定义在 `gateway/platforms/base.py`）是所有平台适配器的基类，定义了平台无关的消息处理管线。

### 2.1 抽象接口（子类必须实现）

| 方法 | 职责 |
|------|------|
| `connect() -> bool` | 连接平台并开始接收消息 |
| `disconnect()` | 断开连接 |
| `send(chat_id, content, reply_to, metadata) -> SendResult` | 发送消息 |
| `get_chat_info(chat_id) -> dict` | 获取聊天信息 |

### 2.2 可选覆盖方法（带默认 fallback）

| 方法 | 默认行为 | 覆盖场景 |
|------|---------|---------|
| `send_typing()` | 空操作 | Telegram/Discord 的 typing 指示器 |
| `send_image()` | 发送 URL 文本 | 原生图片附件 |
| `send_voice()` | 发送路径文本 | 语音消息气泡 |
| `send_video()` | 发送路径文本 | 原生视频播放 |
| `send_document()` | 发送路径文本 | 文件下载附件 |
| `edit_message()` | 返回 `success=False` | 流式响应的 edit-in-place |
| `format_message()` | 原样返回 | Telegram MarkdownV2 转换 |

### 2.3 核心数据结构

```python
# 归一化的入站消息
@dataclass
class MessageEvent:
    text: str
    message_type: MessageType  # TEXT, PHOTO, VOICE, DOCUMENT, COMMAND...
    source: SessionSource      # 平台 + chat_id + user_id + thread_id
    media_urls: List[str]      # 本地缓存的媒体文件路径
    auto_skill: Optional[str]  # 绑定到频道/话题的技能名

# 发送结果
@dataclass
class SendResult:
    success: bool
    message_id: Optional[str]
    error: Optional[str]
    retryable: bool  # True 时基类自动重试
```

> **设计洞察 -- 归一化边界**: `MessageEvent` 和 `SendResult` 是平台世界和 Agent 世界之间的**唯一数据契约**。20 个适配器负责将各自的 SDK 消息对象转换为 `MessageEvent`；`BasePlatformAdapter` 的 `_process_message_background()` 方法则统一处理响应拆分、图片提取、语音合成、媒体投递。这意味着新增一个平台适配器只需实现 4 个抽象方法，所有响应处理逻辑都复用自基类。

---

## 3. 平台适配器全览

| 平台 | 文件 | 协议类型 | 特点 |
|------|------|---------|------|
| Telegram | `telegram.py` | Long polling / Webhook | MarkdownV2 格式化，UTF-16 消息拆分，Forum Topics 支持 |
| Discord | `discord.py` | WebSocket (discord.py) | 2000 字符限制，反应表情生命周期钩子，线程会话 |
| Slack | `slack.py` | Socket Mode (slack-bolt) | Assistant API 集成，线程隔离，compose box 控制 |
| WhatsApp | `whatsapp.py` | Node.js bridge 进程 | whatsapp-web.js 桥接，LID/phone 双标识映射 |
| Signal | `signal.py` | HTTP REST (signal-cli-rest-api) | 端到端加密群组，UUID + phone 双标识 |
| 飞书 Feishu | `feishu.py` | Event Subscription (lark-oapi) | 卡片消息，应用内机器人 |
| 钉钉 DingTalk | `dingtalk.py` | Stream (dingtalk-stream) | 企业内部应用 |
| 企业微信 WeCom | `wecom.py` / `wecom_callback.py` | 回调 + 主动推送 | 双模式：Stream 和 Callback |
| 微信 Weixin | `weixin.py` | 公众号消息回调 | 公众号 / 服务号对接 |
| Matrix | `matrix.py` | Matrix Client-Server API | 去中心化协议，E2E 加密 |
| Email | `email.py` | IMAP + SMTP | 轮询收件箱，邮件线程追踪 |
| SMS | `sms.py` | Twilio API + Webhook | 短信收发，字符限制 |
| Home Assistant | `homeassistant.py` | WebSocket API | 智能家居语音助手集成 |
| Mattermost | `mattermost.py` | WebSocket | 开源 Slack 替代 |
| BlueBubbles | `bluebubbles.py` | HTTP REST | macOS iMessage 桥接 |
| Webhook | `webhook.py` | HTTP POST | 通用 Webhook 入口 |
| API Server | `api_server.py` | HTTP REST API | 程序化 API 接入 |

---

## 4. 会话管理与消息路由

### 4.1 Session Key 构建

`build_session_key()` 是会话隔离的核心，它根据消息来源生成确定性的路由键：

```
# DM 会话：platform:dm:chat_id[:thread_id]
agent:main:telegram:dm:123456

# 群组会话（per-user 隔离）：platform:group:chat_id[:thread_id]:user_id
agent:main:discord:group:789:user_42

# 线程会话（共享模式）：platform:group:chat_id:thread_id
agent:main:slack:channel:C123:T456
```

**隔离策略**可通过 `group_sessions_per_user` 和 `thread_sessions_per_user` 配置项控制。默认情况下：
- DM 和群组中每个用户独立会话
- 线程（Forum Topic / Discord Thread / Slack Thread）中所有用户共享一个会话

### 4.2 会话过期与自动重置

`SessionStore` 支持三种重置策略（`SessionResetPolicy`）：

- **idle**: 空闲超过 N 分钟自动重置
- **daily**: 每天固定时间（如凌晨 4:00）重置
- **both**: 同时启用以上两种

自动重置时，系统会先通过 `_flush_memories_for_session()` 让 Agent 提取并保存记忆/技能，确保有价值的上下文不会丢失。

### 4.3 消息中断与队列

`BasePlatformAdapter.handle_message()` 实现了**非阻塞消息处理**：

1. 首条消息 -- 立即在 `_active_sessions` 中注册 session_key，然后 `asyncio.create_task()` 启动后台处理
2. 后续消息（会话忙碌时）-- 存入 `_pending_messages` 并触发 `asyncio.Event` 中断当前 Agent
3. 特权命令（`/approve`, `/deny`, `/stop`, `/new`）-- 绕过队列直接内联处理，避免死锁

> **设计洞察 -- 中断安全**: 照片突发（album burst）场景下，多张图片会在毫秒间隔内到达。系统通过 `merge_pending_message_event()` 将同一会话的连续 PHOTO 事件合并为一个 `MessageEvent`，而非逐张中断 Agent。这个细节防止了图片丢失和不必要的上下文切换。

---

## 5. DM 配对安全机制

Gateway 不使用静态的用户 ID 白名单作为唯一授权方式，而是提供了基于一次性配对码的审批流程（`gateway/pairing.py`）：

**安全参数**（遵循 OWASP + NIST SP 800-63-4）：

| 参数 | 值 | 说明 |
|------|---|------|
| 配对码长度 | 8 字符 | 32 字符无歧义字母表（排除 0/O, 1/I） |
| 随机源 | `secrets.choice()` | 密码学安全随机 |
| 有效期 | 1 小时 | 超时自动失效 |
| 平台待审上限 | 3 个 | 防止资源耗尽 |
| 频率限制 | 每用户每 10 分钟 1 次 | 防止暴力尝试 |
| 失败锁定 | 5 次失败后锁定 1 小时 | 防止穷举攻击 |
| 文件权限 | `chmod 0600` | 仅文件所有者可读写 |

**流程**: 未知用户发送消息 -> Gateway 生成配对码 -> 用户收到码 -> 在本地 CLI 中 `hermes approve <code>` -> 用户 ID 写入已授权列表。

---

## 6. 流式响应投递

`GatewayStreamConsumer`（`gateway/stream_consumer.py`）实现了 Agent 流式输出到平台消息的桥接：

1. Agent 在 worker 线程中同步调用 `stream_delta_callback(text)`
2. `on_delta()` 将文本片段推入 `queue.Queue`（线程安全）
3. 异步 `run()` 任务从队列消费，按 `edit_interval`（默认 1 秒）频率调用 `adapter.edit_message()` 更新同一条消息
4. 流式结束后执行最终编辑，移除光标指示器（` ▉`）

这种 **send-then-edit** 模式在 Telegram、Discord、Slack 上均得到原生支持，为用户提供逐字呈现的实时体验。

---

## 7. 投递路由

`DeliveryRouter`（`gateway/delivery.py`）负责 cron 任务和 Agent 响应的目标路由：

| 目标格式 | 行为 |
|---------|------|
| `"origin"` | 回到消息发起的原始聊天 |
| `"local"` | 写入本地文件 `~/.hermes/cron/output/` |
| `"telegram"` | 发送到 Telegram 的 Home Channel |
| `"telegram:123456"` | 发送到指定 Telegram chat_id |
| `"discord:789:thread_123"` | 发送到 Discord 指定频道的指定线程 |

---

## 8. 事件钩子系统

`HookRegistry`（`gateway/hooks.py`）在 Gateway 生命周期的关键节点触发事件：

- `gateway:startup` -- 网关启动
- `session:start` / `session:end` / `session:reset` -- 会话生命周期
- `agent:start` / `agent:step` / `agent:end` -- Agent 处理过程
- `command:*` -- 任意 slash 命令执行

钩子从 `~/.hermes/hooks/` 目录自动发现，每个钩子由 `HOOK.yaml`（元数据）和 `handler.py`（异步处理函数）组成。**钩子中的异常被捕获并记录，永远不会阻塞主管线**。

---

## 关键设计总结

1. **一个进程，一个事件循环**: 所有平台共享同一个 asyncio 事件循环，通过 `asyncio.create_task()` 并发处理来自不同平台的消息
2. **归一化抽象层**: `MessageEvent` / `SendResult` 是平台与 Agent 之间的唯一边界，新增平台只需实现 4 个抽象方法
3. **会话隔离可配**: DM per-user、群组 per-user、线程共享 -- 三种模式通过配置切换
4. **安全前置**: DM 配对码、用户白名单、SSRF 防护（redirect guard）、缓存文件路径遍历检查 -- 安全不是事后补丁
5. **优雅降级**: 适配器连接失败后自动重试；发送失败先重试网络错误、再 fallback 纯文本；流式不支持时回退为一次性发送

---

| 上一节 | 下一节 |
|--------|--------|
| [0.4 工具与技能概览](./04-tools-skills-overview.md) | [0.6 端到端数据流](./06-end-to-end-flow.md) |
