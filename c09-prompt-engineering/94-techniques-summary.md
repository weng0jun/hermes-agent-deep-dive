# 9.4 Prompt 设计技巧总结

> **定位**: 本节将前三节中提炼的 Prompt 设计特点按四个维度（结构技巧、行为技巧、认知技巧、效率技巧）整理为可复用的原则清单。每条原则都附有 Hermes Agent 中的具体实例和来源文件。

## 涉及的文件

本节是对 Chapter 9 全部源文件的横向总结，不引入新的文件。

| 文件 | 关联技巧数 |
|------|-----------|
| `agent/prompt_builder.py` | 15+ |
| `agent/context_compressor.py` | 8+ |
| `tools/delegate_tool.py` | 5+ |
| `tools/memory_tool.py` | 4+ |
| `tools/session_search_tool.py` | 3+ |
| `agent/prompt_caching.py` | 2 |

---

## 四类技巧总览

```mermaid
mindmap
  root((Prompt 设计技巧))
    结构技巧
      条件注入
      XML 语义分区
      三层 Description
      双层强化
    行为技巧
      对立面框架
      正反对称引导
      行为序列约束
      穷举式行为分类
    认知技巧
      Handoff 身份分离
      环境模型修正
      非对称错误成本
      先验偏差矫正
    效率技巧
      缓存友好稳定性
      极简子 Agent
      量化触发阈值
      命名即语义
```

---

## 一、结构技巧 -- 如何组织 Prompt

### 1.1 条件注入 (Conditional Injection)

**原则**: 只在相关条件满足时才注入 Prompt 段落，避免无关信息占用 token 和分散注意力。

**实例**:
- 工具引导只在对应工具加载后注入（`run_agent.py:3152-3159`）
- Platform Hints 只在 platform 已设置时注入（`run_agent.py:3282-3284`）
- Tool Enforcement 只在模型名匹配规则时注入（`run_agent.py:3171-3195`）
- OpenAI 专用 Guidance 只在 model 包含 "gpt" 或 "codex" 时注入
- Google 专用 Guidance 只在 model 包含 "gemini" 或 "gemma" 时注入

**底层原理**: LLM 的指令遵循能力随 System Prompt 长度增加而下降。条件注入将 System Prompt 控制在 "最小必要" 的范围内。

### 1.2 XML 语义分区 (XML Semantic Zoning)

**原则**: 用 XML 标签将长 Prompt 分成语义区域，标签名本身是额外的行为锚点。

**实例**: `OPENAI_MODEL_EXECUTION_GUIDANCE` 中的 6 个 XML 区域（`prompt_builder.py:198-253`）：
```
<tool_persistence>     -- 标签名暗示 "坚持"
<mandatory_tool_use>   -- 标签名暗示 "强制"
<act_dont_ask>         -- 标签名暗示 "行动"
<prerequisite_checks>  -- 标签名暗示 "前置条件"
<verification>         -- 标签名暗示 "验证"
<missing_context>      -- 标签名暗示 "缺失"
```

**底层原理**: GPT 系列模型在预训练数据中大量接触过 XML 结构化内容，对 XML 标签有较高的注意力权重。标签名构成了一种 **零样本的行为提示**。

### 1.3 三层 Description (Three-Layer Description)

**原则**: 工具 Description 按 What(功能) -> When(场景) -> How(操作) 三层组织。

**实例**: `delegate_task` 的 description（`delegate_tool.py:965-990`）：
- What: "Spawn one or more subagents to work on tasks in isolated contexts."
- When: "WHEN TO USE / WHEN NOT TO USE" 对照表
- How: "IMPORTANT" 部分的约束和注意事项

**底层原理**: LLM 在选择工具时的决策过程是：先判断功能是否匹配（What），再判断场景是否适合（When），最后确定参数（How）。三层结构匹配这个决策链。

### 1.4 双层强化 (Dual-Layer Reinforcement)

**原则**: 关键行为指令在 System Prompt 和 Tool Description 中重复出现。

**实例**: "Do NOT save task progress to memory" 同时出现在：
- `MEMORY_GUIDANCE`（System Prompt 层，`prompt_builder.py:152-153`）
- `memory` schema description（Tool 层，`memory_tool.py:498-499`）

**底层原理**: System Prompt 和 Tool Description 在 LLM 的注意力机制中有不同的权重窗口。双层出现确保指令在两个权重窗口中都有锚点。

---

## 二、行为技巧 -- 如何引导 LLM 行为

### 2.1 对立面框架 (Contrastive Framing)

**原则**: 用优先级对比替代直接否定，正向指令比 "don't do X" 更有效。

**实例**:
- "prioritize being genuinely useful over being verbose"（`prompt_builder.py:140`）
- "User preferences and corrections > environment facts > procedural knowledge"（`memory_tool.py:496`）

**底层原理**: LLM 对否定指令的遵循度低于正向指令（"don't be verbose" 反而会让 LLM 关注 "verbose" 这个概念）。对立面框架用正向优先级替代否定，避免了否定指令的 "反向激活" 效应。

### 2.2 正反对称引导 (Symmetric Guidance)

**原则**: 同时列出 "应该使用" 和 "不应该使用" 的场景，并为不应使用的场景提供替代方案。

**实例**: `delegate_task` 的 WHEN TO USE / WHEN NOT TO USE 对照（`delegate_tool.py:976-982`）：
```
WHEN NOT TO USE (use these instead):
- Mechanical multi-step work -> use execute_code
- Single tool call -> just call the tool directly
- Tasks needing user interaction -> subagents cannot use clarify
```

**底层原理**: LLM 在多工具环境中倾向 "就近选择"（选最近看到的或最复杂的工具）。显式列出替代路径在决策空间中建立分流点。

### 2.3 行为序列约束 (Behavioral Sequencing)

**原则**: 在 LLM 的默认行为链中插入前置步骤。

**实例**:
- "use session_search to recall it before asking them to repeat themselves"（`prompt_builder.py:159-161`）
- "check whether prerequisite discovery, lookup, or context-gathering steps are needed"（`prompt_builder.py:232-233`）

**底层原理**: LLM 有 "直达终点" 的倾向（跳过中间步骤直接给出答案/提问）。序列约束将必要的前置步骤硬编码为行为链的一部分。

### 2.4 穷举式行为分类 (Exhaustive Behavioral Classification)

**原则**: 将所有合法响应分为几类，然后显式排除非法类别。

**实例**: `TOOL_USE_ENFORCEMENT_GUIDANCE`（`prompt_builder.py:182-185`）：
```
Every response should either (a) contain tool calls that make progress, or
(b) deliver a final result to the user. Responses that only describe intentions
without acting are not acceptable.
```

**底层原理**: 比规则 "always use tools" 更精确，因为它允许合法的不使用工具的情况（最终回复），同时排除了唯一不合法的情况（纯意图描述）。

---

## 三、认知技巧 -- 如何修正 LLM 的认知模型

### 3.1 Handoff 身份分离 (Handoff Identity Separation)

**原则**: 用 "来自另一个助手/上下文窗口" 的叙事建立身份断点。

**实例**:
- `SUMMARY_PREFIX`: "This is a handoff from a previous context window"（`context_compressor.py:36`）
- Summarizer Preamble: "for a DIFFERENT assistant"（`context_compressor.py:352`）

**底层原理**: LLM 默认将消息序列中的所有内容视为 "我的对话"。身份断点创建了一个认知边界，让 LLM 将摘要中的请求视为 "已被处理的历史" 而非 "待处理的指令"。

### 3.2 环境模型修正 (Environment Model Correction)

**原则**: 显式否定 LLM 的错误默认假设，建立正确的环境理解。

**实例**:
- "There is no user present" for cron platform（`prompt_builder.py:338`）
- "Your memory and user profile describe the USER, not the system you are running on"（`prompt_builder.py:217-218`）
- "Never assume a repository lives at /workspace/..."（`delegate_tool.py:117-118`）

**底层原理**: LLM 的默认假设来自训练数据的统计分布（大多数对话有用户、大多数代码环境在 /workspace）。当实际环境与统计分布不同时，需要显式修正。

### 3.3 非对称错误成本 (Asymmetric Error Cost)

**原则**: 告诉 LLM 两种错误的代价不同，引导它偏向代价更低的一侧。

**实例**: Skills 强制加载指令（`prompt_builder.py:773-774`）：
```
"Err on the side of loading — it is always better to have context you don't need
than to miss critical steps, pitfalls, or established workflows."
```

**底层原理**: LLM 天然倾向保守（少做比多做安全）。通过改变感知到的错误成本（多加载 << 漏加载），矫正保守偏向。

### 3.4 先验偏差矫正 (Prior Bias Correction)

**原则**: 显式指出 LLM 训练数据中的统计偏差，并提供正确的行为。

**实例**:
- "FTS5 defaults to AND which misses sessions"（`session_search_tool.py:513`）
- "Never assume a repository lives at /workspace/"（`delegate_tool.py:117`）
- 工具语境下的 mandatory_tool_use 列表（`prompt_builder.py:208-218`）

**底层原理**: LLM 的 "常识" 是训练数据的统计结果，某些统计结果在特定上下文中是错误的。显式列出这些错误并提供替代方案，比期望 LLM 自己发现更可靠。

---

## 四、效率技巧 -- 如何优化 Token 使用

### 4.1 缓存友好稳定性 (Cache-Friendly Stability)

**原则**: System Prompt 在会话内保持稳定，最大化 prefix cache hit rate。

**实例**:
- `_build_system_prompt()` 结果缓存在 `self._cached_system_prompt`（`run_agent.py:3120-3128`）
- `prompt_caching.py` 的 `system_and_3` 策略将 System Prompt 作为第一个 cache breakpoint
- 时间戳冻结在会话开始时（不随每轮更新）

**数据**: Anthropic 的 prompt caching 可将多轮对话的 input token 成本降低 ~75%。

### 4.2 极简子 Agent (Minimal Sub-Agent)

**原则**: 子 Agent 的 System Prompt 只保留任务相关信息，省略所有 "装饰层"。

**实例**: 子 Agent 跳过 Memory、Skills、Context Files、Platform Hints（`delegate_tool.py:90-122`）：
```python
child = AIAgent(
    ...
    skip_context_files=True,
    skip_memory=True,
    ...
)
```

**数据**: 父 Agent System Prompt ~2000+ tokens，子 Agent ~200 tokens，节省 90% 的 System Prompt token。

### 4.3 量化触发阈值 (Quantified Trigger Thresholds)

**原则**: 用数值阈值替代模糊描述，提高触发一致性并减少 LLM 的判断 token 消耗。

**实例**:
- "5+ tool calls" 作为 Skill 创建阈值（`prompt_builder.py:164`）
- "~1600 characters" 作为 SMS 长度限制（`prompt_builder.py:349`）
- "up to 10 MB / 20 MB" 作为 WeCom 文件大小限制（`prompt_builder.py:372-373`）

**底层原理**: 数值阈值将开放式判断转化为比较操作，LLM 在执行比较时消耗的推理 token 远少于模糊评估。

### 4.4 命名即语义 (Naming as Semantics)

**原则**: 段落名、标签名、模式名本身编码行为暗示，无需额外解释。

**实例**:
- "Remaining Work" vs "Next Steps" -- 前者是参考，后者是指令（`context_compressor.py:364`）
- `<act_dont_ask>` -- 标签名直接编码了行为（`prompt_builder.py:222`）
- `REFERENCE ONLY` -- 大写强调 + 自解释命名（`context_compressor.py:35`）

**底层原理**: LLM 对命名有统计层面的语义理解。好的命名本身就是一条零 token 成本的指令。

---

## 技巧全景对照表

| 编号 | 技巧 | 类别 | 核心来源文件 | 一句话描述 |
|------|------|------|------------|-----------|
| 1.1 | 条件注入 | 结构 | `run_agent.py` | 只在条件满足时注入段落 |
| 1.2 | XML 语义分区 | 结构 | `prompt_builder.py` | XML 标签名是行为锚点 |
| 1.3 | 三层 Description | 结构 | `delegate_tool.py` | What -> When -> How |
| 1.4 | 双层强化 | 结构 | `prompt_builder.py` + `memory_tool.py` | 同一指令在两个层次重复 |
| 2.1 | 对立面框架 | 行为 | `prompt_builder.py` | 用优先级对比替代否定 |
| 2.2 | 正反对称引导 | 行为 | `delegate_tool.py` | 同时列出应该和不应该 |
| 2.3 | 行为序列约束 | 行为 | `prompt_builder.py` | 在默认行为链中插入前置步骤 |
| 2.4 | 穷举式行为分类 | 行为 | `prompt_builder.py` | 列举合法类别，排除非法类别 |
| 3.1 | Handoff 身份分离 | 认知 | `context_compressor.py` | "来自另一个助手" 的身份断点 |
| 3.2 | 环境模型修正 | 认知 | `prompt_builder.py` + `delegate_tool.py` | 显式否定错误默认假设 |
| 3.3 | 非对称错误成本 | 认知 | `prompt_builder.py` | 偏向代价更低的错误方向 |
| 3.4 | 先验偏差矫正 | 认知 | `session_search_tool.py` + `delegate_tool.py` | 指出训练数据中的统计偏差 |
| 4.1 | 缓存友好稳定性 | 效率 | `run_agent.py` + `prompt_caching.py` | System Prompt 会话内不变 |
| 4.2 | 极简子 Agent | 效率 | `delegate_tool.py` | 子 Agent 省略装饰层 |
| 4.3 | 量化触发阈值 | 效率 | `prompt_builder.py` | 数值替代模糊描述 |
| 4.4 | 命名即语义 | 效率 | `context_compressor.py` | 命名本身编码行为暗示 |

---

## 设计原则间的关系

```mermaid
graph TB
    subgraph Structure["结构技巧"]
        S1["条件注入"]
        S2["XML 语义分区"]
        S3["三层 Description"]
        S4["双层强化"]
    end

    subgraph Behavior["行为技巧"]
        B1["对立面框架"]
        B2["正反对称引导"]
        B3["行为序列约束"]
        B4["穷举式行为分类"]
    end

    subgraph Cognition["认知技巧"]
        C1["Handoff 身份分离"]
        C2["环境模型修正"]
        C3["非对称错误成本"]
        C4["先验偏差矫正"]
    end

    subgraph Efficiency["效率技巧"]
        E1["缓存友好稳定性"]
        E2["极简子 Agent"]
        E3["量化触发阈值"]
        E4["命名即语义"]
    end

    S1 -->|"减少 token"| E1
    S4 -->|"强化行为"| B1
    B3 -->|"修正认知"| C2
    C3 -->|"量化表达"| E3
    C1 -->|"结构支撑"| S2
    E4 -->|"节省 token"| E1

    style Structure fill:#e8f5e9,stroke:#333
    style Behavior fill:#fff3e0,stroke:#333
    style Cognition fill:#e3f2fd,stroke:#333
    style Efficiency fill:#fce4ec,stroke:#333
```

**结构支撑行为**: 条件注入确保行为指令只在相关时出现，XML 分区让行为指令互不干扰。

**行为修正认知**: 行为序列约束的前提是修正 LLM 对环境的错误认知。

**认知驱动效率**: 量化阈值让 LLM 用比较操作替代推理，命名语义让指令 "自解释"。

**效率反馈结构**: 缓存友好性要求 Prompt 结构保持稳定，这反过来约束了条件注入的时机（会话级而非轮次级）。

---

## 小结

Hermes Agent 的 Prompt 工程不是孤立的文本优化，而是一个与架构深度耦合的系统：

1. **Prompt 结构服务于运行时架构** -- 条件注入与工具注册系统配合，缓存稳定性与 Anthropic API 配合
2. **行为矫正来自实际失败模式** -- OpenAI 空承诺、Google 相对路径、/workspace 假设都是真实的 bug 报告催生的矫正
3. **认知修正基于 LLM 行为学** -- 否定指令的反向激活、身份延续假设、保守偏向都有研究基础
4. **效率优化贯穿全栈** -- 从 Prompt 措辞（命名即语义）到缓存策略（system_and_3）到架构设计（极简子 Agent）

这 16 条原则构成了一个可复用的 Prompt 设计框架，适用于任何需要精细控制 LLM 行为的 Agent 系统。

---

> 上一节 [9.3 上下文与记忆 Prompt](./93-context-memory-prompts.md) | 返回 [Chapter 9 目录](./README.md)
