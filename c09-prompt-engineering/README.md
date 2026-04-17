# Chapter 9: Prompt 工程 -- Prompt Engineering

> Hermes Agent 的 Prompt 不是静态文本，而是一个动态组装系统：根据模型族、平台、加载的工具集、用户记忆和项目上下文，在运行时拼装出一个量身定制的 System Prompt。本章不罗列 Prompt 内容，而是提炼其设计特点和背后的基本原则。

## 本章结构

| 节 | 主题 | 核心问题 |
|---|------|---------|
| [9.1 System Prompt 组装](./91-system-prompt-assembly.md) | 动态组装流程与安全扫描 | System Prompt 如何根据模型、平台、工具集动态生成？ |
| [9.2 工具 Prompt](./92-tool-prompts.md) | Schema description 设计与子 Agent Prompt | 工具的 description 如何引导 LLM 正确使用工具？ |
| [9.3 上下文与记忆 Prompt](./93-context-memory-prompts.md) | 压缩 Handoff、Memory/Session 引导 | 上下文压缩和记忆注入如何在 Prompt 层面协同工作？ |
| [9.4 技巧总结](./94-techniques-summary.md) | 结构/行为/认知/效率四类技巧整理 | Hermes 的 Prompt 设计遵循哪些可复用的基本原则？ |

## 关键数字

- **3 个** Prompt 核心文件：`prompt_builder.py`(1,037 行)、`prompt_caching.py`(72 行)、`context_compressor.py`(820 行)
- **12+ 个** System Prompt 组成段落（Identity, Tool Guidance, Memory, Skills, Context Files, Timestamp, Platform Hints, Environment Hints, Subscription, Tool Enforcement, Model-Specific Guidance, Model Identity）
- **13 个** PLATFORM_HINTS 条目（WhatsApp, Telegram, Discord, Slack, Signal, Email, Cron, CLI, SMS, BlueBubbles, Weixin, WeCom, 以及 WSL 环境提示）
- **10 个** `_CONTEXT_THREAT_PATTERNS` -- 注入攻击检测正则
- **10 个** `_CONTEXT_INVISIBLE_CHARS` -- 不可见 Unicode 字符检测
- **4 个** Anthropic cache_control 断点（system + 最近 3 条消息）
- **20,000 字符** 单个 Context File 上限（70% head + 20% tail 截断策略）
- **最长文件** `tools/delegate_tool.py`(1,103 行) -- 含子 Agent prompt 构建
- **最短文件** `agent/prompt_caching.py`(72 行) -- 精简的缓存标记注入

## 与邻章的关系

- **Chapter 2 (Agent Core)** 覆盖了 `_build_system_prompt` 在对话循环中的调用时机，本章聚焦 Prompt 内容的设计与组装逻辑。
- **Chapter 3 (Tool System)** 覆盖了工具注册和分发机制，本章聚焦工具 schema.description 的措辞设计原则。
- **Chapter 4 (Skills & Learning)** 覆盖了 Skills 系统的完整生命周期，本章聚焦 `build_skills_system_prompt()` 输出的索引格式和强制加载指令。
- **Chapter 5 (Memory & Context)** 覆盖了 Memory Provider 架构和上下文压缩算法，本章聚焦 SUMMARY_PREFIX 的 handoff 语义和 MEMORY_GUIDANCE 的措辞设计。

## 核心架构图

```mermaid
graph TB
    subgraph Build["_build_system_prompt() 组装流程"]
        direction TB
        ID["1. Identity<br/>SOUL.md / DEFAULT_AGENT_IDENTITY"]
        TG["2. Tool Guidance<br/>Memory + Session + Skills"]
        SUB["3. Subscription<br/>Nous 订阅能力块"]
        ENF["4. Tool Enforcement<br/>模型条件注入"]
        SYS["5. User System Message<br/>外部传入"]
        MEM["6. Memory Block<br/>MEMORY.md + USER.md"]
        SKI["7. Skills Index<br/>build_skills_system_prompt()"]
        CTX["8. Context Files<br/>HERMES.md / AGENTS.md / .cursorrules"]
        TS["9. Timestamp + Model Info"]
        ENV["10. Environment Hints<br/>WSL / Termux"]
        PLT["11. Platform Hints<br/>WhatsApp / Telegram / CLI..."]
    end

    ID --> TG --> SUB --> ENF --> SYS --> MEM --> SKI --> CTX --> TS --> ENV --> PLT

    PLT --> JOIN["join with double newline"]
    JOIN --> CACHE["prompt_caching.py<br/>cache_control 断点注入"]
    CACHE --> API["API 调用"]

    style Build fill:#f5f5f5,stroke:#333
```

## 导航

| 上一章 | 下一章 |
|--------|--------|
| [Chapter 8: RL 训练](../c08-rl-training/README.md) | [Chapter 10: 设计哲学](../c10-design-philosophy/README.md) |
