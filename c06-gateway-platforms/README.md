# Chapter 6: 消息网关与多平台 -- Gateway & Multi-Platform

> Hermes Agent 的消息网关（Gateway）是一个**单进程多平台**的消息中间层：一个 `GatewayRunner` 实例在单个 asyncio 事件循环中同时驱动 20 个平台适配器，将 Telegram、Discord、Slack、飞书、钉钉、企业微信等异构协议统一为 `MessageEvent` / `SendResult` 的标准契约，然后将消息路由到 `AIAgent` 引擎。

## 本章结构

| 节 | 主题 | 核心问题 |
|---|------|---------|
| [6.1 Gateway 架构](./61-gateway-architecture.md) | GatewayRunner、平台注册、生命周期管理 | Gateway 如何启动、连接、管理 20 个平台？ |
| [6.2 平台适配器](./62-platform-adapters.md) | BasePlatformAdapter 接口、Telegram/Discord/飞书实现对比 | 20 个适配器如何统一到一个抽象层？ |
| [6.3 会话与投递](./63-session-delivery.md) | Session 管理、DM Pairing、消息投递、流式消费 | 消息从进入 Gateway 到投递回用户经历了哪些环节？ |

## 涉及的文件

| 文件 | 角色 |
|------|------|
| `gateway/run.py` | `GatewayRunner` -- 网关主控制器，管理所有适配器生命周期 |
| `gateway/platforms/base.py` | `BasePlatformAdapter` -- 20 个平台的 ABC 抽象基类 |
| `gateway/session.py` | `SessionStore` / `SessionSource` / `build_session_key()` -- 会话存储与路由 |
| `gateway/delivery.py` | `DeliveryRouter` / `DeliveryTarget` -- 消息投递路由 |
| `gateway/pairing.py` | `PairingStore` -- DM 配对码授权机制 |
| `gateway/hooks.py` | `HookRegistry` -- 生命周期事件钩子 |
| `gateway/stream_consumer.py` | `GatewayStreamConsumer` -- 流式响应 edit-in-place 投递 |
| `gateway/channel_directory.py` | Channel Directory -- 频道目录缓存 |
| `gateway/mirror.py` | Session Mirroring -- 跨平台消息镜像 |
| `gateway/platforms/*.py` | 20 个具体平台适配器实现 |

## 关键数字

- **20 个**平台适配器（telegram, discord, slack, whatsapp, signal, feishu, dingtalk, wecom, weixin, matrix, email, sms, homeassistant, mattermost, bluebubbles, webhook, api_server, telegram_network, wecom_callback, wecom_crypto）
- **4 层安全防线**：allowlist + DM pairing + SSRF 防护 + 文件缓存验证
- **3 种投递目标**：origin（回到来源）、local（保存到文件）、platform:chat_id（指定平台/频道）
- **2 种流式投递策略**：edit-in-place（逐步编辑消息）和 fallback send（发送新消息）

## 与其他章节的关系

- **c02 (Agent 引擎)** -- Gateway 为每个会话创建和缓存 `AIAgent` 实例，通过 `_handle_message()` 将 `MessageEvent` 转化为 Agent 的 `run_conversation()` 调用
- **c07 (终端环境)** -- Gateway 层面通过 `config.yaml` 的 `terminal` 配置桥接到环境变量，终端层专注于代码执行后端，而 Gateway 专注于消息收发
- **c05 (记忆与上下文)** -- Gateway 在会话过期时触发 `_flush_memories_for_session()` 自动保存记忆，连接了记忆系统与会话生命周期
