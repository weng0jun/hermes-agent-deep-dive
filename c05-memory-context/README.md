# Chapter 5: 记忆与上下文管理 -- Memory & Context Management

> Hermes Agent 的记忆系统解决两个根本问题：**跨会话持久化**（Agent 下次见到用户时还记得什么）和**单会话上下文压缩**（对话超出上下文窗口时如何不丢失关键信息）。本章深入三个核心子系统的架构与算法。

## 本章结构

| 节 | 主题 | 核心问题 |
|---|------|---------|
| [5.1 记忆架构](./51-memory-architecture.md) | MemoryManager、BuiltinProvider、Plugin Provider、MEMORY.md 格式 | 内置记忆与外部插件如何共存而不冲突？ |
| [5.2 上下文压缩](./52-context-compression.md) | ContextCompressor 算法、head/tail 保护、summary 模板、token 预算 | 对话超过上下文窗口时，哪些信息被保留、哪些被丢弃？ |
| [5.3 跨会话召回](./53-session-search.md) | session_search 工具、FTS5 索引、LLM 摘要、Insights 分析 | Agent 如何从数百个历史会话中精准召回相关信息？ |

## 关键数字

- **2 个** 内置记忆文件：MEMORY.md（2,200 字符上限）+ USER.md（1,375 字符上限）
- **8 个** Memory Provider 插件（honcho, holographic, mem0, hindsight, byterover, retaindb, supermemory, openviking）
- **1 个** 外部插件上限 -- MemoryManager 强制 builtin + 至多 1 个外部 Provider
- **`_MIN_SUMMARY_TOKENS = 2000`** -- 摘要输出的最低 token 预算
- **`_SUMMARY_RATIO = 0.20`** -- 压缩内容的 20% 分配给摘要
- **`_SUMMARY_TOKENS_CEILING = 12_000`** -- 摘要 token 绝对上限
- **`_SUMMARY_FAILURE_COOLDOWN_SECONDS = 600`** -- 摘要失败后的冷却期（10 分钟）
- **`MAX_SESSION_CHARS = 100_000`** -- session_search 单会话截断上限

## 与邻章的关系

- **Chapter 2 (Agent Core)** 覆盖了上下文压缩的触发时机（`run_agent.py` 在每轮 API 调用后检查 `should_compress()`），本章深入压缩算法的内部机制和记忆架构的完整设计。
- **Chapter 3 (Tool System)** 覆盖了工具注册模式，本章的 `memory` 和 `session_search` 工具遵循同样的 `registry.register()` 模式，但侧重其业务语义。
- **Chapter 4 (Skills & Learning)** 覆盖了技能系统，记忆与技能的分工是：memory 存储**稳定事实**（用户偏好、环境信息），skill 存储**可复用流程**（解决方案模板）。

## 核心架构图

```mermaid
graph TB
    subgraph MemoryLayer["记忆层 (Memory Layer)"]
        MM["MemoryManager<br/>memory_manager.py"] -->|always| BP["BuiltinMemoryProvider<br/>MEMORY.md + USER.md"]
        MM -->|at most 1| EP["External Plugin Provider<br/>(honcho / mem0 / ...)"]
    end

    subgraph ContextLayer["上下文层 (Context Layer)"]
        CE["ContextEngine (ABC)<br/>context_engine.py"]
        CC["ContextCompressor<br/>context_compressor.py"]
        CE -.->|default impl| CC
    end

    subgraph RecallLayer["召回层 (Recall Layer)"]
        SS["session_search tool<br/>session_search_tool.py"]
        FTS["SQLite FTS5<br/>hermes_state.py"]
        AUX["Auxiliary LLM<br/>(summarization)"]
        SS --> FTS
        SS --> AUX
    end

    subgraph AgentCore["Agent Core (run_agent.py)"]
        RA["run_agent.py"]
    end

    RA -->|build_system_prompt| MM
    RA -->|prefetch_all| MM
    RA -->|sync_all| MM
    RA -->|should_compress / compress| CC
    RA -->|tool call| SS

    BP -->|frozen snapshot| RA
    EP -->|prefetch context| RA
    CC -->|compressed messages| RA
    SS -->|summaries| RA
```

## 文件索引

| 文件 | 职责 | 行数 |
|------|------|------|
| `agent/memory_manager.py` | 记忆编排器，协调 builtin + 外部 Provider | ~362 |
| `agent/memory_provider.py` | MemoryProvider 抽象基类，定义生命周期协议 | ~232 |
| `tools/memory_tool.py` | memory 工具，MEMORY.md / USER.md 读写 | ~555 |
| `agent/context_compressor.py` | 上下文压缩器，lossy summarization 算法 | ~821 |
| `agent/context_engine.py` | ContextEngine 抽象基类 | ~185 |
| `agent/context_references.py` | @file / @url / @diff 上下文引用 | ~520 |
| `tools/session_search_tool.py` | 跨会话 FTS5 搜索 + LLM 摘要 | ~555 |
| `agent/insights.py` | 使用洞察分析引擎 | ~790 |
| `plugins/memory/` | 8 个 Memory Provider 插件 | -- |

---

| 上一章 | 下一章 |
|--------|--------|
| [Chapter 4: 技能与学习](../c04-skills-learning/README.md) | [Chapter 6: 网关与平台](../c06-gateway-platforms/README.md) |
