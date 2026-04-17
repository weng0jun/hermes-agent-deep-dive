# Chapter 2: Agent 核心引擎 -- The Conversation Machine

> 从 `AIAgent.__init__` 完成的那一刻开始，系统进入了一台精密的对话机器。本章拆解这台机器的四个核心子系统：对话循环如何驱动工具调用直到任务完成、多模型抽象层如何让 11 种 Provider 共用一套代码路径、上下文管理如何在 token 预算内保住关键信息、以及流式传输与重试机制如何在网络不可靠的现实中保持健壮。

## 本章结构

| 节 | 主题 | 核心问题 |
|---|------|---------|
| [2.1 对话循环](./21-conversation-loop.md) | `run_conversation` 的主循环 | 一次 `run_conversation` 调用内部发生了什么？迭代预算如何控制？中断如何处理？ |
| [2.2 多模型抽象层](./22-model-abstraction.md) | OpenAI SDK 统一客户端 + Provider 路由 | 如何用一套代码路径驱动 Anthropic、OpenAI、Gemini、DeepSeek 等 11 种 Provider？ |
| [2.3 上下文管理](./23-context-management.md) | `ContextCompressor` 自动压缩 | 当对话超过 token 阈值时，系统如何决定压缩什么、保护什么？ |
| [2.4 流式响应与重试](./24-streaming-retry.md) | 流式处理、stale 检测、jittered backoff | 流式传输如何工作？连接中断后如何恢复？Provider 故障时如何切换？ |

## 关键数字

| 参数 | 值 | 位置 |
|------|------|------|
| 默认迭代上限 | `max_iterations = 90` | `AIAgent.__init__:561` |
| 并行工具 worker 数 | `_MAX_TOOL_WORKERS = 8` | `run_agent.py:237` |
| API 超时 | `HERMES_API_TIMEOUT = 1800.0` 秒 | `run_agent.py:5052` |
| 流读取超时 | `HERMES_STREAM_READ_TIMEOUT = 120.0` 秒 | `run_agent.py:5053` |
| 流停滞超时 | `HERMES_STREAM_STALE_TIMEOUT = 180.0` 秒 | `run_agent.py:5457` |
| 上下文压力冷却 | `_CONTEXT_PRESSURE_COOLDOWN = 300` 秒 | `run_agent.py:539` |
| 最小摘要 token | `_MIN_SUMMARY_TOKENS = 2000` | `context_compressor.py:46` |
| 摘要比例 | `_SUMMARY_RATIO = 0.20` | `context_compressor.py:48` |
| 摘要 token 上限 | `_SUMMARY_TOKENS_CEILING = 12_000` | `context_compressor.py:50` |
| 最大重试次数 | `max_retries = 3` | `run_conversation` 内部 |
| 最大压缩尝试次数 | `max_compression_attempts = 3` | `run_conversation` 内部 |
| 最小上下文长度 | `MINIMUM_CONTEXT_LENGTH = 64_000` | `model_metadata.py:92` |
| 上下文探测阶梯 | `[128K, 64K, 32K, 16K, 8K]` | `model_metadata.py:78-84` |

## 核心文件索引

| 文件 | 行数 | 职责 |
|------|------|------|
| `run_agent.py` | 10,829 | Agent 引擎：对话循环、API 调用、错误恢复、工具调度 |
| `agent/context_compressor.py` | 821 | 上下文压缩：head/tail 保护、LLM 摘要、工具输出裁剪 |
| `agent/context_engine.py` | 185 | 上下文引擎抽象基类（可插拔架构） |
| `agent/error_classifier.py` | 821 | API 错误分类：优先级管道、结构化恢复建议 |
| `agent/retry_utils.py` | 58 | Jittered 指数退避：去相关并发重试 |
| `agent/model_metadata.py` | 1,094 | 模型元数据：上下文长度解析、token 估算、本地服务器探测 |
| `agent/anthropic_adapter.py` | 1,411 | Anthropic Messages API 适配器：消息转换、OAuth、thinking 块管理 |
| `agent/prompt_builder.py` | -- | System prompt 组装：身份、记忆、技能、平台提示 |
| `agent/auxiliary_client.py` | -- | 辅助 LLM 客户端：Provider 路由、摘要调用 |

## 与邻章的关系

- **c01 (启动与配置)** 完成了 Provider 解析、API key 加载、config.yaml 读取。本章从 `AIAgent` 实例化完成后开始。
- **c03 (工具系统)** 将深入工具注册、schema 生成、`handle_function_call` 的内部机制。本章只关注工具如何被调度（并行 vs 串行）和执行结果如何回流到对话循环。
- **c05 (记忆与上下文)** 将深入 Memory Provider 插件和持久化记忆。本章只涉及 `ContextCompressor` 作为上下文管理的默认引擎。

## 设计主线

本章涉及 Hermes Agent 五大设计主题中的三个：

1. **巨石核心 + 模块化扩展** -- `run_agent.py` 是 10,829 行的巨石，但通过 `agent/` 包拆出了 28 个专职模块。`ContextEngine` 基类允许第三方插件替换压缩策略。
2. **多模型抽象层** -- OpenAI SDK 作为统一客户端，`anthropic_adapter.py` 将 Anthropic Messages API 双向翻译为 OpenAI 格式，`error_classifier.py` 统一 11 种 Provider 的错误语义。
3. **自我改进闭环** -- 上下文压缩使用结构化摘要模板追踪 "已解决的问题" 和 "待完成的工作"，确保压缩后的 Agent 仍然知道自己在做什么，而不是从头开始。

---

> 下一章: [c03 -- 工具系统](../c03-tool-system/README.md)
> 上一章: [c01 -- 启动与配置](../c01-bootstrap-config/README.md)
