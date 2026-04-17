# 6.2 平台适配器 -- BasePlatformAdapter 接口与实现对比

> **定位**: 本节聚焦 Gateway 的适配器抽象层。`BasePlatformAdapter` 作为 20 个平台适配器的 ABC 基类，定义了消息收发、会话中断、媒体处理的完整契约。我们将剖析这个基类的设计，然后对比 Telegram、Discord 和飞书三个代表性实现，揭示跨平台统一抽象的挑战和应对策略。

## 涉及的文件

| 文件 | 职责 | 行数参考 |
|------|------|---------|
| `gateway/platforms/base.py` | `BasePlatformAdapter` ABC + `MessageEvent` / `SendResult` 数据类 | 全文 |
| `gateway/platforms/telegram.py` | `TelegramAdapter` -- 使用 python-telegram-bot | 全文 |
| `gateway/platforms/discord.py` | `DiscordAdapter` -- 使用 discord.py | 全文 |
| `gateway/platforms/feishu.py` | `FeishuAdapter` -- 使用 lark-oapi + WebSocket | 全文 |
| `gateway/platforms/helpers.py` | `MessageDeduplicator` / `ThreadParticipationTracker` 辅助工具 | 全文 |

---

## 1. BasePlatformAdapter: 抽象契约

`BasePlatformAdapter` (`gateway/platforms/base.py:779`) 是所有平台适配器的抽象基类。它定义了 4 个 `@abstractmethod` 和 15+ 个可选覆写方法，形成了一个 **必选方法 + 可选扩展** 的分层接口。

### 必选方法（Abstract Methods）

```python
# gateway/platforms/base.py:942-977
class BasePlatformAdapter(ABC):

    @abstractmethod
    async def connect(self) -> bool:
        """连接到平台并开始接收消息"""

    @abstractmethod
    async def disconnect(self) -> None:
        """断开平台连接"""

    @abstractmethod
    async def send(self, chat_id, content, reply_to=None, metadata=None) -> SendResult:
        """发送文本消息到指定聊天"""

    @abstractmethod
    async def get_chat_info(self, chat_id) -> Dict[str, Any]:
        """获取聊天/频道信息"""
```

### 可选覆写方法

| 方法 | 默认行为 | 覆写场景 |
|------|---------|---------|
| `send_typing(chat_id)` | 空操作 | Telegram/Discord 支持"正在输入"指示器 |
| `stop_typing(chat_id)` | 空操作 | Discord 的持续 typing loop 需要显式停止 |
| `send_image(chat_id, url, caption)` | 将 URL 作为文本发送 | 平台支持原生图片附件 |
| `send_animation(chat_id, url, caption)` | 委托给 `send_image` | Telegram 的 GIF 自动播放 |
| `send_voice(chat_id, audio_path)` | 将路径作为文本发送 | Telegram 的语音气泡 |
| `send_video(chat_id, video_path)` | 将路径作为文本发送 | 平台支持内联视频播放 |
| `send_document(chat_id, file_path)` | 将路径作为文本发送 | 平台支持文件附件下载 |
| `edit_message(chat_id, msg_id, content)` | 返回 `success=False` | 流式响应的 edit-in-place |
| `format_message(content)` | 原样返回 | Telegram MarkdownV2 转义 |
| `on_processing_start(event)` | 空操作 | Discord 添加眼睛 reaction |
| `on_processing_complete(event, outcome)` | 空操作 | Discord 添加完成/失败 reaction |

---

## 2. 统一数据模型

### MessageEvent: 入站消息

所有平台适配器将原始消息转换为统一的 `MessageEvent` (`gateway/platforms/base.py:656`)：

```python
@dataclass
class MessageEvent:
    text: str                                    # 消息文本
    message_type: MessageType = MessageType.TEXT  # TEXT/PHOTO/VOICE/DOCUMENT/...
    source: SessionSource = None                 # 来源信息（平台/聊天/用户）
    raw_message: Any = None                      # 原始平台消息对象
    message_id: Optional[str] = None             # 平台消息 ID
    media_urls: List[str] = field(...)           # 媒体本地文件路径
    media_types: List[str] = field(...)          # MIME 类型
    reply_to_message_id: Optional[str] = None    # 引用消息 ID
    reply_to_text: Optional[str] = None          # 引用消息文本
    auto_skill: Optional[str | list[str]] = None # 自动加载的 skill
    internal: bool = False                        # 系统内部事件标记
```

**设计洞察 -- 媒体路径本地化**: `media_urls` 存储的不是平台 URL，而是**本地文件路径**。每个适配器在收到图片/音频/文档时，先下载到 `~/.hermes/cache/images/`（或 `cache/audio/`, `cache/documents/`），然后将本地路径传入 `MessageEvent`。这个设计解决了两个问题：(1) 平台 URL 通常有时效性（Telegram 的文件 URL 约 1 小时过期），本地缓存让后续工具调用可以随时访问；(2) Vision 工具接受本地文件路径，无需额外的 URL 下载逻辑。

### SendResult: 出站结果

```python
@dataclass
class SendResult:
    success: bool
    message_id: Optional[str] = None    # 用于后续 edit_message
    error: Optional[str] = None
    raw_response: Any = None
    retryable: bool = False             # 瞬时网络错误可重试
```

### MessageType 枚举

```python
class MessageType(Enum):
    TEXT = "text"
    LOCATION = "location"
    PHOTO = "photo"
    VIDEO = "video"
    AUDIO = "audio"
    VOICE = "voice"
    DOCUMENT = "document"
    STICKER = "sticker"
    COMMAND = "command"
```

---

## 3. 基类的核心算法

### 3.1 消息处理与中断

`handle_message()` (`gateway/platforms/base.py:1482`) 是基类中最复杂的方法。它实现了会话级并发控制和中断机制：

```mermaid
flowchart TD
    MSG[/"收到 MessageEvent"/]
    CHECK{session_key 在<br/>_active_sessions 中?}
    CMD{是控制命令?<br/>/approve /stop /new ...}
    BYPASS["直接调用 _message_handler<br/>绕过会话守卫"]
    PHOTO{是 PHOTO 类型?}
    QUEUE_PHOTO["合并到 pending 队列<br/>不触发中断"]
    INTERRUPT["设置 pending + 触发中断<br/>interrupt_event.set()"]
    NEW["标记 _active_sessions<br/>创建后台 Task"]

    MSG --> CHECK
    CHECK -->|是| CMD
    CHECK -->|否| NEW
    CMD -->|是| BYPASS
    CMD -->|否| PHOTO
    PHOTO -->|是| QUEUE_PHOTO
    PHOTO -->|否| INTERRUPT
```

关键设计点：

- **同步标记，异步处理** (`file:1553-1561`): `_active_sessions[session_key]` 在 `handle_message()` 中**同步设置**（创建 `asyncio.Event()`），然后才 spawn 后台 Task。这防止了两条消息同时通过 active 检查的竞态条件。
- **控制命令旁路** (`file:1511-1529`): `/approve`、`/deny`、`/stop` 等命令必须绕过会话守卫直接执行，否则会死锁（Agent 在等待 `/approve`，但 `/approve` 被排队等 Agent 完成）。
- **照片合并** (`file:1541-1544`): Telegram 的相册（album）会触发多个近乎同时的 PHOTO 事件。基类将它们合并为单个 `MessageEvent`，避免自我中断。

### 3.2 消息分段与代码块保护

`truncate_message()` (`gateway/platforms/base.py:1941`) 将超长消息拆分为多段，核心难点是**代码块边界保护**：

```python
# gateway/platforms/base.py:2035-2061 (简化)
# 跟踪当前是否在代码块内部
in_code = carry_lang is not None
for line in chunk_body.split("\n"):
    stripped = line.strip()
    if stripped.startswith("```"):
        if in_code:
            in_code = False
        else:
            in_code = True
            lang = stripped[3:].strip().split()[0] if ... else ""

if in_code:
    # 在代码块中间切割 -- 关闭当前块，下一段重新打开
    full_chunk += "\n```"
    carry_lang = lang  # 记住语言标签
```

当拆分点落在三反引号代码块内部时，算法自动在当前段末尾插入 ` ``` ` 关闭代码块，并在下一段开头重新打开同一语言标签的代码块。

另一个保护机制是**行内代码跨越检测** (`file:2019-2033`): 如果切割点位于反引号 `` ` `` 对的中间（奇数个反引号），会回退到反引号之前的空白处切割，防止 MarkdownV2 解析错误。

### 3.3 发送重试与降级

`_send_with_retry()` (`gateway/platforms/base.py:1384`) 实现了三级容错：

```
1. 首次发送
   |
   +--> 成功 -> 返回
   |
   +--> 网络错误 (retryable) -> 指数退避重试 (最多 2 次)
   |     |
   |     +--> 重试成功 -> 返回
   |     |
   |     +--> 全部失败 -> 发送投递失败通知
   |
   +--> 格式错误 (非网络) -> 降级为纯文本重发
   |
   +--> 超时错误 -> 直接返回 (消息可能已送达，不重试)
```

**设计洞察 -- 超时不重试**: 读写超时（`ReadTimeout`/`WriteTimeout`）被单独处理 -- 不重试，也不降级为纯文本。因为请求可能已经到达服务器并成功投递，重试会导致重复消息。这与连接超时（`ConnectTimeout`）不同，后者意味着连接从未建立，安全可重试。

---

## 4. 三平台实现对比

### Telegram (`gateway/platforms/telegram.py`)

| 特性 | 实现方式 |
|------|---------|
| **SDK** | `python-telegram-bot` |
| **连接模式** | 轮询 (polling) 或 Webhook |
| **消息长度限制** | 4096 UTF-16 code units |
| **Markdown** | MarkdownV2 (需要转义 19 个特殊字符) |
| **代理支持** | HTTP/SOCKS 代理 + macOS 系统代理自动检测 |
| **特色功能** | Forum Topics (thread_id), 媒体批量缓冲, 客户端分段消息聚合 |

Telegram 适配器的独特挑战是 **UTF-16 长度计量**。Telegram 的 4096 字符限制按 UTF-16 code units 计算，不是 Unicode codepoints。基类提供了 `utf16_len()` (`base.py:24`) 和 `_prefix_within_utf16_limit()` (`base.py:39`) 工具函数来处理这个差异。

```python
# gateway/platforms/base.py:24-36
def utf16_len(s: str) -> int:
    """Telegram 的 4096 限制按 UTF-16 code units 计算,
    不是 Unicode codepoints. 表情符号占 2 个 code units."""
    return len(s.encode("utf-16-le")) // 2
```

Telegram 适配器还实现了**客户端分段消息聚合** (`_text_batch_delay_seconds`): 当用户发送超过 4096 字符的长消息时，Telegram 客户端会自动将其拆分为多条消息。适配器通过 0.6 秒的缓冲窗口将这些分段重新聚合为一条完整消息。

### Discord (`gateway/platforms/discord.py`)

| 特性 | 实现方式 |
|------|---------|
| **SDK** | `discord.py` |
| **连接模式** | WebSocket (Gateway API) |
| **消息长度限制** | 2000 字符 |
| **Markdown** | 标准 Discord Markdown (无需特殊转义) |
| **代理支持** | HTTP/SOCKS 代理 |
| **特色功能** | Thread 自动创建, Reaction 状态指示, 去重, 频道 skill 绑定 |

Discord 适配器的特色是**处理状态 Reaction**：消息处理开始时添加眼睛 Reaction (`on_processing_start`)，完成后替换为绿色勾或红叉 (`on_processing_complete`)，让用户在 Discord 的长线程中直观看到每条消息的处理状态。

另一个特色是 `ThreadParticipationTracker` (`gateway/platforms/helpers.py`): Discord 的 Thread 消息不一定 @ 机器人。Tracker 记录机器人曾参与过的 Thread，后续消息即使没有 @ 也会被处理，实现更自然的对话体验。

### 飞书 / Lark (`gateway/platforms/feishu.py`)

| 特性 | 实现方式 |
|------|---------|
| **SDK** | `lark-oapi` + 自建 WebSocket 层 |
| **连接模式** | WebSocket 长连接 (优先) 或 HTTP Webhook |
| **消息长度限制** | 无硬限制 (使用 Rich Text / Interactive Card) |
| **Markdown** | 飞书自有 Markdown 方言 |
| **认证** | App ID + App Secret |
| **特色功能** | 消息确认 Reaction, 卡片按钮事件, 串行消息处理队列, Webhook 异常追踪 |

飞书适配器的架构复杂度最高。它支持两种传输模式：

```mermaid
graph LR
    subgraph "WebSocket 模式 (优先)"
        WS["FeishuWSClient<br/>lark_oapi.ws.Client"]
        WS -->|"长连接"| FEISHU["飞书服务器"]
    end

    subgraph "Webhook 模式 (降级)"
        HTTP["aiohttp Web Server<br/>:9000"]
        FEISHU2["飞书服务器"] -->|"POST /webhook"| HTTP
    end
```

飞书适配器还实现了**每聊天串行消息处理**（类似 openclaw 的 `createChatQueue`），确保同一个聊天中的消息按序处理，避免并发 Agent 调用导致的上下文混乱。

---

## 5. 媒体缓存体系

基类定义了三级缓存目录，所有适配器共享：

| 缓存目录 | 用途 | 清理策略 |
|---------|------|---------|
| `~/.hermes/cache/images/` | 图片 (vision 工具) | 24 小时过期 |
| `~/.hermes/cache/audio/` | 音频 (STT 转写) | 24 小时过期 |
| `~/.hermes/cache/documents/` | 文档 (PDF/DOCX/...) | 24 小时过期 |

缓存写入时包含三重安全检查：

1. **Magic bytes 验证** (`_looks_like_image`, `base.py:326`): 检查文件头确认是真实图片，防止将 HTML 错误页面缓存为图片
2. **SSRF 防护** (`is_safe_url`, `base.py:389`): 下载前验证 URL 不指向内网地址
3. **路径遍历防护** (`cache_document_from_bytes`, `base.py:596`): 验证生成的缓存路径不逃逸出缓存目录

---

## 6. 代理（Proxy）支持

基类提供了一套完整的代理解析链 (`gateway/platforms/base.py:148-231`)，支持所有适配器：

```
代理解析优先级:
1. 平台专属变量 (DISCORD_PROXY, TELEGRAM_PROXY)
2. 通用环境变量 (HTTPS_PROXY, HTTP_PROXY, ALL_PROXY)
3. macOS 系统代理自动检测 (scutil --proxy)
```

对于 SOCKS 代理，使用 `aiohttp-socks` 的 `ProxyConnector`，并强制启用 `rdns=True`（远程 DNS 解析）-- 这对于通过代理绕过 DNS 污染至关重要。

---

## 7. 20 个适配器全景

| 适配器 | 文件 | 传输协议 | 认证方式 |
|--------|------|---------|---------|
| Telegram | `telegram.py` | Polling / Webhook | Bot Token |
| Discord | `discord.py` | WebSocket | Bot Token + Intents |
| Slack | `slack.py` | Socket Mode / Events API | App Token + Bot Token |
| WhatsApp | `whatsapp.py` | Node.js Bridge (Baileys) | QR Code |
| Signal | `signal.py` | HTTP (signal-cli REST) | Phone Number |
| 飞书 | `feishu.py` | WebSocket / Webhook | App ID + Secret |
| 钉钉 | `dingtalk.py` | Stream (dingtalk-stream) | Client ID + Secret |
| 企业微信 | `wecom.py` | HTTP API | Bot ID + Secret |
| 微信 | `weixin.py` | XML Callback | Token + AES Key |
| Matrix | `matrix.py` | HTTP (matrix-nio) | User + Password/Token |
| Email | `email.py` | IMAP + SMTP | Email + Password |
| SMS | `sms.py` | HTTP (Twilio) | Account SID + Auth Token |
| Home Assistant | `homeassistant.py` | WebSocket | HASS Token |
| Mattermost | `mattermost.py` | WebSocket | Token |
| BlueBubbles | `bluebubbles.py` | HTTP (iMessage Bridge) | Server URL + Password |
| Webhook | `webhook.py` | HTTP Server | API Key |
| API Server | `api_server.py` | HTTP REST | API Key |
| Telegram Network | `telegram_network.py` | Fallback IP Transport | Bot Token |
| WeCom Callback | `wecom_callback.py` | HTTP Callback | Token + AES Key |
| WeCom Crypto | `wecom_crypto.py` | 加密工具库 | -- |

---

## 小结

| 设计维度 | 选择 | 原因 |
|---------|------|------|
| 抽象层次 | 4 个 abstract + 15+ 可选覆写 | 最小化子类实现成本，渐进增强 |
| 数据模型 | `MessageEvent` / `SendResult` | 统一入站/出站契约 |
| 媒体处理 | 本地缓存 + magic bytes 验证 | 应对平台 URL 时效性 + 安全防护 |
| 投递编排 | 基类 Template Method | 20 个平台共享拆分/重试/降级逻辑 |
| 并发控制 | 同步标记 + 异步处理 | 防止同一会话的竞态重入 |

---

| 上一篇 | 下一篇 |
|--------|--------|
| [6.1 Gateway 架构](./61-gateway-architecture.md) | [6.3 会话与投递](./63-session-delivery.md) |
