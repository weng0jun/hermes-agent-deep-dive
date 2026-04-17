# Chapter 0: 全局架构总览 -- Project Overview

> Hermes Agent 是 Nous Research 构建的自我改进 AI Agent：一个能从经验中创建技能、跨会话记忆用户偏好、通过 20 个消息平台对话、并在本地到云端 7 种终端后端执行代码的全栈 Agent 系统。

## 本章结构

| 节 | 主题 | 核心问题 |
|---|------|---------|
| [0.1 架构全景](./01-architecture-landscape.md) | 系统分层与组件关系 | 整个系统由哪些层组成？它们如何协作？ |
| [0.2 启动流程概览](./02-bootstrap-overview.md) | 从命令行到会话就绪 | `hermes` 命令背后发生了什么？ |
| [0.3 Agent 引擎概览](./03-agent-engine-overview.md) | 对话循环与工具执行 | 一轮对话的完整生命周期是什么？ |
| [0.4 工具与技能概览](./04-tools-skills-overview.md) | 51 个工具 + 91 个技能 | Agent 有哪些能力？如何组织？ |
| [0.5 网关与平台概览](./05-gateway-platforms-overview.md) | 多平台消息网关 | 一个进程如何服务 20 个平台？ |
| [0.6 端到端数据流](./06-end-to-end-flow.md) | 从用户消息到 Agent 响应 | 一条消息从发送到回复经历了哪些环节？ |

## 关键数字

- **191,729 行** Python 核心代码（不含测试和技能脚本）
- **10,829 行** `run_agent.py` -- 系统最大的单文件，Agent 引擎核心
- **51 个注册工具**（`tools/registry.py` 的 `registry.register()` 调用）
- **20 个消息平台适配器**（Telegram, Discord, Slack, WhatsApp, Signal, 飞书, 钉钉, 微信...）
- **11 个 Tool Call Parser**（适配 Hermes, DeepSeek, Qwen, Llama, Kimi, GLM, Mistral 等模型族）
- **7 个终端后端**（local, Docker, SSH, Daytona, Singularity, Modal, managed_modal）
- **91 个 Skill 目录**，跨 18 个类别
- **7+ 个 Memory Provider 插件**
