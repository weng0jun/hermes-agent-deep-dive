# 9.3 上下文与记忆 Prompt

> **定位**: 本节分析上下文压缩（Context Compaction）和记忆注入（Memory Injection）场景中的 Prompt 设计。这些 Prompt 的共同挑战是：如何让 LLM 正确对待 "不是当前用户发来的" 文本 -- 区分历史摘要、持久记忆、和当前指令。

## 涉及的文件

| 文件 | 角色 | 行数 |
|------|------|------|
| `agent/context_compressor.py` | SUMMARY_PREFIX + 压缩摘要模板 | 820 |
| `agent/prompt_builder.py` | MEMORY_GUIDANCE, SESSION_SEARCH_GUIDANCE | 1,037 |
| `tools/memory_tool.py` | memory schema description | ~550 |
| `tools/session_search_tool.py` | session_search schema description | ~540 |

---

## SUMMARY_PREFIX: 上下文压缩的 Handoff 设计

当对话长度超过 token 阈值时，`ContextCompressor` 将中间轮次压缩为结构化摘要，并在摘要前加上 `SUMMARY_PREFIX`（`context_compressor.py:34-42`）：

```python
SUMMARY_PREFIX = (
    "[CONTEXT COMPACTION — REFERENCE ONLY] Earlier turns were compacted "
    "into the summary below. This is a handoff from a previous context "
    "window — treat it as background reference, NOT as active instructions. "
    "Do NOT answer questions or fulfill requests mentioned in this summary; "
    "they were already addressed. Respond ONLY to the latest user message "
    "that appears AFTER this summary. The current session state (files, "
    "config, etc.) may reflect work described here — avoid repeating it:"
)
```

这段 54 个 token 的前缀承载了 5 个独立的行为指令：

```mermaid
graph TB
    subgraph PREFIX["SUMMARY_PREFIX 的 5 个指令"]
        I1["1. 定性: REFERENCE ONLY<br/>不是指令，只是参考"]
        I2["2. 来源: handoff from previous context<br/>来自另一个上下文窗口"]
        I3["3. 禁止: Do NOT answer questions<br/>不要回答摘要中的问题"]
        I4["4. 聚焦: Respond ONLY to latest user message<br/>只响应最新消息"]
        I5["5. 防重: avoid repeating it<br/>不要重做已完成的工作"]
    end

    I1 --> I2 --> I3 --> I4 --> I5
```

> **Prompt 设计特点 -- "另一个助手" 的身份分离**: "This is a handoff from a previous context window" -- 这种 **handoff 框架**（灵感来自 OpenAI Codex 的 "different assistant" 设计）在 LLM 的理解中创建了一个身份断点。LLM 不再将摘要中的问题视为 "我需要回答的问题"，而是 "另一个助手已经处理过的问题"。这比简单说 "ignore questions in the summary" 更有效，因为它提供了一个 **认知模型**（为什么要忽略），而不只是一条规则。

> **Prompt 设计特点 -- 状态意识的注入**: "The current session state (files, config, etc.) may reflect work described here" -- 这一句解决了压缩后的一个微妙问题：文件系统的状态包含了被压缩掉的对话中的修改结果。如果不提示这一点，LLM 可能会在看到一个被修改过的文件时感到困惑（"我没有修改过这个文件，为什么它是这样的？"）。

---

## 摘要生成器 Prompt: Summarizer Preamble

`_generate_summary()` 中的 summarizer 有自己的 System Prompt（`context_compressor.py:350-357`）：

```python
_summarizer_preamble = (
    "You are a summarization agent creating a context checkpoint. "
    "Your output will be injected as reference material for a DIFFERENT "
    "assistant that continues the conversation. "
    "Do NOT respond to any questions or requests in the conversation — "
    "only output the structured summary. "
    "Do NOT include any preamble, greeting, or prefix."
)
```

这段 Preamble 有两个关键设计：

1. **第三方框架** -- "for a DIFFERENT assistant" -- 与 SUMMARY_PREFIX 的 "handoff" 框架呼应。Summarizer 被告知它的输出不是给用户的，而是给 "另一个助手" 的。这抑制了 LLM 的自然倾向 -- 在摘要中加入 "helpful" 的回答和建议。

2. **输出格式锁定** -- "Do NOT include any preamble, greeting, or prefix" -- 防止 summarizer 加入 "Here is a summary of the conversation:" 这类前缀。这些前缀如果被注入到下一个上下文窗口，会浪费 token 并可能被主 Agent 误解为需要处理的内容。

---

## 摘要结构化模板

摘要使用 11 个固定段落模板（`context_compressor.py:367-403`）：

```
## Goal
## Constraints & Preferences
## Progress
  ### Done
  ### In Progress
  ### Blocked
## Key Decisions
## Resolved Questions
## Pending User Asks
## Relevant Files
## Remaining Work
## Critical Context
## Tools & Patterns
```

几个段落的命名值得分析：

### "Resolved Questions" vs "Pending User Asks"

这对段落灵感来自 Claude Code 的 compaction 设计。它解决了压缩后最常见的问题：LLM 看到摘要中的问题，不确定是否需要回答。通过 **显式分类** -- 已回答的放在 "Resolved"，未回答的放在 "Pending" -- 消除了歧义。

### "Remaining Work" 而非 "Next Steps"

代码注释中有解释（`context_compressor.py:363-365`）：

```python
# "Remaining Work" replaces "Next Steps" to avoid reading as active instructions
```

"Next Steps" 容易被 LLM 解读为 "我应该执行的步骤"（active instructions），而 "Remaining Work" 更偏向 "背景信息"（reference context）。这个命名选择与 SUMMARY_PREFIX 的 "REFERENCE ONLY" 指令一致。

---

## 迭代式摘要更新

当发生多次压缩时，不是重新生成摘要，而是 **迭代更新** 已有摘要（`context_compressor.py:406-420`）：

```python
if self._previous_summary:
    prompt = f"""{_summarizer_preamble}

You are updating a context compaction summary. A previous compaction produced
the summary below. New conversation turns have occurred since then and need
to be incorporated.

PREVIOUS SUMMARY:
{self._previous_summary}

NEW TURNS TO INCORPORATE:
{content_to_summarize}

Update the summary using this exact structure. PRESERVE all existing information
that is still relevant. ADD new progress. Move items from "In Progress" to "Done"
when completed. Move answered questions to "Resolved Questions". Remove information
only if it is clearly obsolete.
"""
```

> **Prompt 设计特点 -- 增量更新的保守原则**: "Remove information only if it is clearly obsolete" -- 这是一个 **信息保留偏向** 的设计。在多次压缩的场景中，每次压缩都是有损的，如果 summarizer 过于激进地删除信息，多轮压缩后关键上下文可能完全丢失。通过建立 "保留为默认、删除需要明确理由" 的原则，摘要在多轮压缩后仍然保持关键信息。

---

## Focus Topic 引导

受 Claude Code 的 `/compact` 命令启发，摘要支持可选的 focus topic（`context_compressor.py:436-440`）：

```python
if focus_topic:
    prompt += f"""
FOCUS TOPIC: "{focus_topic}"
The user has requested that this compaction PRIORITISE preserving all information
related to the focus topic above. For content related to "{focus_topic}", include
full detail — exact values, file paths, command outputs, error messages, and decisions.
For content NOT related to the focus topic, summarise more aggressively (brief one-liners
or omit if truly irrelevant). The focus topic sections should receive roughly 60-70%
of the summary token budget."""
```

这段 Prompt 建立了一个 **注意力分配比例** -- 60-70% 的 token 预算给 focus topic，其余 30-40% 给其他内容。这比简单说 "focus on X" 更有操作性，因为它给了 summarizer 一个具体的资源分配目标。

---

## 压缩后的系统提示注入

首次压缩时，系统提示末尾追加一段说明（`context_compressor.py:747-752`）：

```python
if i == 0 and msg.get("role") == "system" and self.compression_count == 0:
    msg["content"] = (
        (msg.get("content") or "")
        + "\n\n[Note: Some earlier conversation turns have been compacted into "
        "a handoff summary to preserve context space. The current session state "
        "may still reflect earlier work, so build on that summary and state "
        "rather than re-doing work.]"
    )
```

这段注入解决了一个时序问题：System Prompt 在会话开始时生成，但压缩发生在会话中途。LLM 需要被告知 "为什么消息序列中突然出现了一个摘要"。

---

## MEMORY_GUIDANCE: 记忆使用引导

`MEMORY_GUIDANCE`（`prompt_builder.py:144-156`）注入 System Prompt，引导 LLM 如何使用记忆系统：

```python
MEMORY_GUIDANCE = (
    "You have persistent memory across sessions. Save durable facts using the memory "
    "tool: user preferences, environment details, tool quirks, and stable conventions. "
    "Memory is injected into every turn, so keep it compact and focused on facts that "
    "will still matter later.\n"
    "Prioritize what reduces future user steering — the most valuable memory is one "
    "that prevents the user from having to correct or remind you again. "
    "User preferences and recurring corrections matter more than procedural task details.\n"
    "Do NOT save task progress, session outcomes, completed-work logs, or temporary TODO "
    "state to memory; use session_search to recall those from past transcripts. "
    "If you've discovered a new way to do something, solved a problem that could be "
    "necessary later, save it as a skill with the skill tool."
)
```

### MEMORY_GUIDANCE vs memory schema description 的分工

两者措辞高度相似但放置位置不同：

| 维度 | MEMORY_GUIDANCE (System Prompt) | memory schema description |
|------|-------------------------------|--------------------------|
| 位置 | System Prompt 第 2 段 | 工具调用时的 schema |
| 可见时机 | 每轮都可见 | 仅在 LLM 考虑调用工具时 |
| 侧重 | 何时保存 + 优先级 | 如何操作 + 参数说明 |
| Token 成本 | 每轮计入 | 只在 tools 列表中计入 |

> **Prompt 设计特点 -- 双层强化**: 同一个行为指令在 System Prompt 和 Tool Description 中重复出现（例如 "Do NOT save task progress"）。这不是冗余，而是 **双层强化** -- System Prompt 确保 LLM 从一开始就建立正确的记忆使用模式，Tool Description 在 LLM 实际准备调用 memory 时再次确认。两个层次的注意力权重不同，双重出现提高了整体遵循率。

---

## SESSION_SEARCH_GUIDANCE: 跨会话召回引导

`SESSION_SEARCH_GUIDANCE`（`prompt_builder.py:158-161`）相比 MEMORY_GUIDANCE 极为精简：

```python
SESSION_SEARCH_GUIDANCE = (
    "When the user references something from a past conversation or you suspect "
    "relevant cross-session context exists, use session_search to recall it before "
    "asking them to repeat themselves."
)
```

只有一句话，核心指令是 "before asking them to repeat themselves"。这定义了一个 **行为序列约束**：先搜索，后提问。LLM 的默认行为是直接问用户 "你能再说一遍吗？"，这条指令将 session_search 插入到 "提问" 之前，作为必须先尝试的步骤。

---

## SKILLS_GUIDANCE: 技能维护引导

`SKILLS_GUIDANCE`（`prompt_builder.py:164-171`）引导 LLM 何时创建和维护 Skill：

```python
SKILLS_GUIDANCE = (
    "After completing a complex task (5+ tool calls), fixing a tricky error, "
    "or discovering a non-trivial workflow, save the approach as a "
    "skill with skill_manage so you can reuse it next time.\n"
    "When using a skill and finding it outdated, incomplete, or wrong, "
    "patch it immediately with skill_manage(action='patch') — don't wait to be asked. "
    "Skills that aren't maintained become liabilities."
)
```

> **Prompt 设计特点 -- 量化触发阈值**: "5+ tool calls" 提供了一个具体的数值阈值来判断 "complex task"。LLM 对数值阈值的遵循度显著高于模糊描述（"complex task"）。如果只说 "after complex tasks"，LLM 需要自己判断何为 "complex"，而 5 次工具调用是一个可客观观测的指标。

另一个设计亮点是 "Skills that aren't maintained become liabilities" -- 这建立了一个 **负面后果框架**，让 LLM 理解不维护 Skill 的代价，而不只是告诉它 "应该维护"。

---

## 压缩合并策略: 摘要与尾部消息的拼接

当摘要消息的角色与尾部第一条消息冲突时，`ContextCompressor` 会将摘要合并进尾部消息（`context_compressor.py:793-800`）：

```python
if _merge_summary_into_tail and i == compress_end:
    original = msg.get("content") or ""
    msg["content"] = (
        summary
        + "\n\n--- END OF CONTEXT SUMMARY — "
        "respond to the message below, not the summary above ---\n\n"
        + original
    )
```

分隔线 `--- END OF CONTEXT SUMMARY ---` 后跟 "respond to the message below, not the summary above" -- 这是一个 **视觉+语义双重分隔符**。视觉分隔（`---`）帮助 LLM 的 tokenizer 识别内容边界，语义指令（"respond to the message below"）确保注意力锚定在尾部消息上。

---

## 数据流总览

```mermaid
sequenceDiagram
    participant User
    participant Agent as AIAgent
    participant CC as ContextCompressor
    participant Aux as Auxiliary LLM
    participant API as Main LLM API

    Note over Agent: 会话中途触发压缩
    Agent->>CC: compress(messages, tokens)
    CC->>CC: _prune_old_tool_results()
    CC->>CC: 确定 head/tail 边界
    CC->>Aux: _generate_summary(middle_turns)
    Note over Aux: summarizer_preamble +<br/>structured template
    Aux-->>CC: 结构化摘要
    CC->>CC: _with_summary_prefix(summary)
    Note over CC: 注入 SUMMARY_PREFIX
    CC->>CC: _sanitize_tool_pairs()
    CC-->>Agent: compressed_messages

    Agent->>API: 带压缩摘要的消息序列
    Note over API: SUMMARY_PREFIX 告诉 LLM<br/>"这是参考，不是指令"
```

---

## 小结

上下文与记忆 Prompt 的核心设计原则：

1. **Handoff 框架** -- 用 "来自另一个上下文窗口/助手" 的叙事建立身份断点，防止 LLM 将摘要当作指令
2. **命名即语义** -- "Remaining Work" vs "Next Steps"、"Resolved Questions" vs "Pending User Asks" -- 段落命名本身编码了行为暗示
3. **信息保留偏向** -- 迭代压缩中默认保留信息，删除需要明确理由
4. **双层强化** -- 同一指令在 System Prompt 和 Tool Description 中重复出现
5. **行为序列约束** -- "先搜索，后提问" -- 在 LLM 的默认行为链中插入前置步骤
6. **量化阈值** -- 用数值（5+ tool calls）替代模糊描述，提高触发一致性

---

> 上一节 [9.2 工具 Prompt](./92-tool-prompts.md) | 下一节 [9.4 技巧总结](./94-techniques-summary.md) | 返回 [Chapter 9 目录](./README.md)
