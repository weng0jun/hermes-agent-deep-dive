# 0.1 架构全景

> **定位**: 本节从 10,000 英尺视角俯瞰 Hermes Agent 的整体分层架构。读完之后你会知道每一层负责什么、核心模块之间如何协作，以及整个系统的几个关键设计特征。

## 涉及的文件

| 文件 / 目录 | 角色 |
|---|---|
| `run_agent.py` | 引擎核心 -- AIAgent 类，10,829 行 |
| `model_tools.py` | 工具编排层 -- 发现、分发、异步桥接 |
| `tools/registry.py` | 工具自注册中心 -- ToolRegistry 单例 |
| `toolsets.py` | Toolset 组合与解析 |
| `hermes_cli/main.py` | CLI 入口 -- argparse 子命令路由 |
| `gateway/run.py` | Gateway 入口 -- 平台适配器生命周期 |
| `gateway/platforms/` | 20 个消息平台适配器 |
| `agent/` | 引擎辅助模块 -- 28 个子模块 |
| `tools/` | 51 个注册工具的实现 |
| `skills/` | 91 个 Skill 目录 |

---

## 分层架构总览

Hermes Agent 采用 **巨石核心 + 模块化扩展** 的架构风格。系统可以从上到下划分为四层：

### 1. 入口层 (Entry Layer)

两个独立入口把用户请求注入系统：

- **CLI 入口** (`hermes_cli/main.py`) -- 提供 `hermes chat`、`hermes gateway`、`hermes setup` 等十余个子命令。通过 argparse 路由到对应处理器，最终实例化 `AIAgent`。
- **Gateway 入口** (`gateway/run.py`) -- `GatewayRunner` 管理 20 个平台适配器的生命周期。每个适配器（Discord、Telegram、Slack、飞书等）将平台消息转换为统一格式后送入引擎层。

### 2. 引擎层 (Engine Layer)

这是整个系统的心脏，核心是 `run_agent.py` 中的 **AIAgent** 类。它承担：

- **对话循环** -- 接收用户消息，调用 LLM，解析 tool calls，执行工具，将结果送回 LLM，循环直至完成。
- **多模型抽象** -- 以 OpenAI SDK 为统一客户端，通过 11 种 Tool Call Parser 兼容 Anthropic、OpenRouter、本地模型等 7 种终端后端。
- **上下文管理** -- `ContextCompressor` 在 token 预算内压缩历史消息；`PromptBuilder` 动态组装 system prompt（含 Skills、Memory、环境提示）。
- **容错与重试** -- `error_classifier` 对 API 错误分类，`retry_utils` 提供 jittered backoff，支持模型自动 failover。

引擎层还依赖 `agent/` 包下的 28 个子模块，涵盖 prompt 缓存、用量计费、模型元数据、轨迹保存等职责。

### 3. 服务层 (Service Layer)

服务层通过 Registry 模式向引擎层暴露能力：

- **ToolRegistry** (`tools/registry.py`) -- 全局单例，每个工具文件在 import 时调用 `registry.register()` 完成自注册，引擎通过 `get_definitions()` 获取 schema、通过 `dispatch()` 执行工具。
- **model_tools.py** -- 触发所有工具模块的 import（发现），并提供 `get_tool_definitions()`、`handle_function_call()` 等公共 API。
- **Toolset 组合** (`toolsets.py`) -- 将 51 个工具按场景分组（research、full_stack、messaging 等），支持组合与覆盖。
- **Skills 系统** (`tools/skills_tool.py` + `skills/`) -- 91 个 Skill 目录，Agent 可在运行时创建、检索、执行 Skill，实现自我改进闭环。
- **Memory 系统** (`tools/memory_tool.py` + `agent/memory_manager.py`) -- 7+ 种 Memory Provider（本地 JSON、Honcho 等），跨会话记忆持久化。

### 4. 平台层 (Platform Layer)

`gateway/platforms/` 下的 20 个适配器（继承自 `base.py`）处理各平台的协议差异：认证、消息格式转换、附件处理、webhook 回调等。每个适配器独立部署，通过 Gateway 统一管理。

> **设计洞察 -- 巨石核心的取舍**: `run_agent.py` 以 10,829 行承载了引擎层的全部职责。这是一种有意识的取舍 -- 对话循环、tool call 解析、上下文压缩、重试逻辑之间存在密切的数据依赖，拆分反而会增加跨模块协调成本。Nous Research 的策略是：核心保持单文件以保证内聚性，辅助逻辑抽取到 `agent/` 的 28 个子模块中逐步减负。

---

## 架构全景图

```mermaid
graph TB
    subgraph Entry["入口层 (Entry Layer)"]
        CLI["CLI<br/>hermes_cli/main.py"]
        GW["Gateway Runner<br/>gateway/run.py"]
    end

    subgraph Engine["引擎层 (Engine Layer)"]
        AGENT["AIAgent<br/>run_agent.py"]
        COMP["ContextCompressor<br/>agent/context_compressor.py"]
        PROMPT["PromptBuilder<br/>agent/prompt_builder.py"]
        META["ModelMetadata<br/>agent/model_metadata.py"]
        ERR["ErrorClassifier<br/>agent/error_classifier.py"]
        RETRY["RetryUtils<br/>agent/retry_utils.py"]
        CACHE["PromptCaching<br/>agent/prompt_caching.py"]
        PRICE["UsagePricing<br/>agent/usage_pricing.py"]
    end

    subgraph Service["服务层 (Service Layer)"]
        REG["ToolRegistry<br/>tools/registry.py"]
        MT["ModelTools<br/>model_tools.py"]
        TS["Toolsets<br/>toolsets.py"]
        SKILL["Skills System<br/>tools/skills_tool.py + skills/"]
        MEM["Memory System<br/>tools/memory_tool.py"]
        TOOLS["51 Tools<br/>tools/*.py"]
    end

    subgraph Platform["平台层 (Platform Layer)"]
        DISC["Discord<br/>platforms/discord.py"]
        TG["Telegram<br/>platforms/telegram.py"]
        SLACK["Slack<br/>platforms/slack.py"]
        FEISHU["Feishu<br/>platforms/feishu.py"]
        MORE["...16 more adapters"]
    end

    LLM["LLM Backends<br/>OpenAI / Anthropic / OpenRouter / Local"]

    CLI --> AGENT
    GW --> AGENT
    AGENT --> COMP
    AGENT --> PROMPT
    AGENT --> META
    AGENT --> ERR
    AGENT --> RETRY
    AGENT --> CACHE
    AGENT --> PRICE
    AGENT -->|"OpenAI SDK"| LLM
    AGENT --> MT
    MT --> REG
    MT --> TS
    REG --> TOOLS
    TOOLS --> SKILL
    TOOLS --> MEM
    GW --> DISC
    GW --> TG
    GW --> SLACK
    GW --> FEISHU
    GW --> MORE
    DISC --> AGENT
    TG --> AGENT
    SLACK --> AGENT
    FEISHU --> AGENT
```

---

## 核心组件表

| Component | File | Responsibility |
|---|---|---|
| AIAgent | `run_agent.py` | 对话循环、tool call 解析与执行、模型 failover |
| ToolRegistry | `tools/registry.py` | 工具自注册、schema 查询、handler 分发 |
| ModelTools | `model_tools.py` | 工具发现（import 触发注册）、公共 API 封装 |
| ContextCompressor | `agent/context_compressor.py` | token 预算管理、历史消息压缩 |
| PromptBuilder | `agent/prompt_builder.py` | system prompt 动态组装（Skills + Memory + 环境） |
| ModelMetadata | `agent/model_metadata.py` | 模型上下文长度探测、token 估算 |
| ErrorClassifier | `agent/error_classifier.py` | API 错误分类、failover 决策 |
| MemoryManager | `agent/memory_manager.py` | 跨会话记忆上下文构建 |
| GatewayRunner | `gateway/run.py` | 平台适配器生命周期管理 |
| PlatformBase | `gateway/platforms/base.py` | 平台适配器抽象基类 |
| Toolsets | `toolsets.py` | 工具集组合与解析 |
| SkillsTool | `tools/skills_tool.py` | Skill 创建、检索、执行 |

---

## 关键设计特征

### Registry 自注册模式

每个工具文件在模块级别调用 `registry.register()`，无需在中心位置维护工具清单。`model_tools.py` 只需 import 所有工具模块即可完成发现。这种 **Import-time Registration** 模式让新增工具的成本降到最低 -- 只需创建一个 `.py` 文件并在其中调用 `register()`。

### 多模型抽象层

所有 LLM 调用统一走 `OpenAI` SDK（`from openai import OpenAI`），通过 `base_url` 参数切换后端。11 种 Tool Call Parser 处理各家 LLM 在 tool calling 协议上的差异（有的返回 JSON，有的返回 XML，有的嵌套在 content 中），向引擎层屏蔽协议碎片化。

### 自我改进闭环

Skills + Memory + Session Search 构成一个闭环：Agent 在执行任务时创建 Skill（可复用的知识/工具），跨会话 Memory 保持上下文延续，Session Search 允许回溯历史对话。这使得 Agent 能从经验中学习并持续改进。

> **设计洞察 -- Registry 的 Import Chain 安全**: `tools/registry.py` 刻意不导入任何工具文件或 `model_tools`，而工具文件只导入 `registry`，`model_tools` 则导入 `registry` + 所有工具模块。这个单向依赖链 (`registry <- tools <- model_tools <- run_agent`) 从根本上消除了循环 import 的可能性，这在一个拥有 51 个工具的系统中至关重要。

### 平台统一网关

20 个消息平台适配器继承同一个 `base.py` 基类，将各平台的消息统一转换后送入 AIAgent。新增平台只需实现基类的抽象方法。Gateway 还支持 channel directory、message delivery、sticker cache 等通用能力，避免每个适配器重复实现。

---

> 下一节 [0.2 启动流程概览](./02-bootstrap-overview.md) | 返回 [Chapter 0 目录](./README.md)
