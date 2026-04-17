# 9.1 System Prompt 动态组装

> **定位**: 本节分析 Hermes Agent 如何在运行时根据模型、平台、工具集和项目上下文，动态拼装出一个完整的 System Prompt。重点不在罗列 Prompt 内容，而在提炼组装流程的设计特点和 Prompt 措辞背后的 LLM 行为学原理。

## 涉及的文件

| 文件 | 角色 | 行数 |
|------|------|------|
| `agent/prompt_builder.py` | System Prompt 各段落的常量定义与构建函数 | 1,037 |
| `run_agent.py:3120-3286` | `_build_system_prompt()` 方法 -- 组装入口 | ~167 |
| `agent/prompt_caching.py` | Anthropic cache_control 断点注入 | 72 |

---

## 组装流程总览

`_build_system_prompt()` 在每次会话开始时调用一次，结果缓存在 `self._cached_system_prompt` 上，只有在上下文压缩事件后才会重建。这个缓存策略直接服务于 Anthropic 的 Prompt Caching -- System Prompt 在整个会话中保持稳定，最大化 prefix cache hit rate。

组装过程按顺序拼接 11 个段落，每个段落根据运行时条件决定是否注入：

```mermaid
graph LR
    subgraph Conditional["条件注入逻辑"]
        C1["SOUL.md 存在?"]
        C2["memory 工具已加载?"]
        C3["模型名匹配 enforcement 规则?"]
        C4["skills 工具已加载?"]
        C5["skip_context_files=False?"]
        C6["platform 已设置?"]
    end

    subgraph Segments["System Prompt 段落"]
        S1["Identity"]
        S2["Tool Guidance"]
        S3["Subscription"]
        S4["Tool Enforcement"]
        S5["User System Message"]
        S6["Memory Block"]
        S7["Skills Index"]
        S8["Context Files"]
        S9["Timestamp"]
        S10["Environment Hints"]
        S11["Platform Hints"]
    end

    C1 -->|Yes| S1a["SOUL.md 内容"]
    C1 -->|No| S1b["DEFAULT_AGENT_IDENTITY"]
    C2 -->|Yes| S2
    C3 -->|Yes| S4
    C4 -->|Yes| S7
    C5 -->|Yes| S8
    C6 -->|Yes| S11
```

---

## 段落 1: Agent Identity

Identity 是 System Prompt 的第一段，决定 LLM 的基础人格。Hermes 采用 **双源优先级** 策略：

1. **SOUL.md**（高优先级）-- 用户在 `~/.hermes/SOUL.md` 中自定义的身份描述，支持完全覆盖默认身份。
2. **DEFAULT_AGENT_IDENTITY**（低优先级）-- 硬编码的默认身份，当 SOUL.md 不存在时生效。

默认身份的措辞值得分析（`prompt_builder.py:134-142`）：

```python
DEFAULT_AGENT_IDENTITY = (
    "You are Hermes Agent, an intelligent AI assistant created by Nous Research. "
    "You are helpful, knowledgeable, and direct. You assist users with a wide "
    "range of tasks including answering questions, writing and editing code, "
    "analyzing information, creative work, and executing actions via your tools. "
    "You communicate clearly, admit uncertainty when appropriate, and prioritize "
    "being genuinely useful over being verbose unless otherwise directed below. "
    "Be targeted and efficient in your exploration and investigations."
)
```

> **Prompt 设计特点 -- 行为对立面的隐性约束**: 注意措辞 "prioritize being genuinely useful over being verbose" -- 不是简单说 "be concise"，而是建立一个优先级对比。这种 **对立面框架** 比直接否定（"don't be verbose"）更有效，因为 LLM 对正向优先级指令的遵循度显著高于否定指令。同样，"admit uncertainty when appropriate" 用条件限定代替绝对规则，避免模型过度自我怀疑。

> **Prompt 设计特点 -- SOUL.md 的全量覆盖而非追加**: 当 SOUL.md 存在时，DEFAULT_AGENT_IDENTITY 被完全替换而非追加。这是一个重要的设计决策 -- 它给予高级用户完全控制 Agent 人格的能力，避免默认身份和自定义身份之间产生矛盾信号。代价是用户必须自己提供完整的身份描述。

---

## 段落 2: 工具感知的行为引导 (Tool-Aware Guidance)

这一段根据 **实际加载的工具** 有选择地注入引导文本：

```python
# run_agent.py:3152-3159
if "memory" in self.valid_tool_names:
    tool_guidance.append(MEMORY_GUIDANCE)
if "session_search" in self.valid_tool_names:
    tool_guidance.append(SESSION_SEARCH_GUIDANCE)
if "skill_manage" in self.valid_tool_names:
    tool_guidance.append(SKILLS_GUIDANCE)
```

这种 **条件注入** 模式的设计意图是：只在工具可用时才告诉 LLM 如何使用它。如果 memory 工具未加载，注入 MEMORY_GUIDANCE 只会浪费 token 并可能导致 LLM 尝试调用不存在的工具。

---

## 段落 4: Tool-Use Enforcement -- 模型适配的行为矫正

这是 Hermes Prompt 工程中最具特色的一段：针对不同模型族注入不同的行为矫正指令。

### 通用 Enforcement

`TOOL_USE_ENFORCEMENT_GUIDANCE`（`prompt_builder.py:173-186`）针对所有需要矫正的模型注入：

```python
TOOL_USE_ENFORCEMENT_GUIDANCE = (
    "# Tool-use enforcement\n"
    "You MUST use your tools to take action — do not describe what you would do "
    "or plan to do without actually doing it. When you say you will perform an "
    "action (e.g. 'I will run the tests', 'Let me check the file', 'I will create "
    "the project'), you MUST immediately make the corresponding tool call in the same "
    "response. Never end your turn with a promise of future action — execute it now.\n"
    ...
)
```

> **Prompt 设计特点 -- 示例驱动的行为锚定**: 注意 "e.g. 'I will run the tests', 'Let me check the file'" -- 这些不是随机示例，而是 LLM 最常出现的 "空承诺" 模式。通过列举具体的失败模式，Prompt 在 LLM 的注意力中建立了 **反模式识别**，比抽象规则更有效。

### 模型条件匹配

注入逻辑通过 `TOOL_USE_ENFORCEMENT_MODELS` 控制（`prompt_builder.py:190`）：

```python
TOOL_USE_ENFORCEMENT_MODELS = ("gpt", "codex", "gemini", "gemma", "grok")
```

配置层面支持四种模式（`run_agent.py:3173-3184`）：
- `"auto"`（默认）-- 匹配硬编码的模型名子串
- `true` -- 所有模型都注入
- `false` -- 永不注入
- `list` -- 自定义模型名匹配模式

### OpenAI 专用矫正

`OPENAI_MODEL_EXECUTION_GUIDANCE`（`prompt_builder.py:196-253`）是最长的单段 Prompt，使用 XML 标签结构化分区：

```
<tool_persistence>    -- 工具调用持久性
<mandatory_tool_use>  -- 强制工具使用场景清单
<act_dont_ask>        -- 行动优先于确认
<prerequisite_checks> -- 前置步骤检查
<verification>        -- 结果验证
<missing_context>     -- 缺失信息处理
```

> **Prompt 设计特点 -- XML 标签的语义分区**: 使用 `<tool_persistence>` 等 XML 标签将长 Prompt 分成独立的语义区域。这不是装饰性的 -- 研究表明 LLM（特别是 GPT 系列）对 XML 标签标记的内容块有更高的注意力权重，标签名本身也构成额外的语义信号。每个标签名都是一个 **行为锚点**：`tool_persistence` 暗示 "坚持使用工具"，`act_dont_ask` 暗示 "做而不问"。

### Google 专用矫正

`GOOGLE_MODEL_OPERATIONAL_GUIDANCE`（`prompt_builder.py:258-276`）针对 Gemini/Gemma 的已知弱点：

- 绝对路径使用（Gemini 容易生成相对路径）
- 先验证后修改（Gemini 容易不读文件就编辑）
- 并行工具调用（Gemini 倾向串行调用）
- 非交互命令标志（Gemini 容易忘记 `-y` 标志）

---

## 段落 7: Skills Index -- 强制加载指令

`build_skills_system_prompt()` 生成的 Skills 索引段落包含一段措辞极强的加载指令（`prompt_builder.py:770-791`）：

```python
"## Skills (mandatory)\n"
"Before replying, scan the skills below. If a skill matches or is even partially relevant "
"to your task, you MUST load it with skill_view(name) and follow its instructions. "
"Err on the side of loading — it is always better to have context you don't need "
"than to miss critical steps, pitfalls, or established workflows. "
```

> **Prompt 设计特点 -- 偏向行动的错误成本框架**: "Err on the side of loading" 和 "it is always better to have context you don't need than to miss critical steps" -- 这是一种 **非对称错误成本** 的表述。告诉 LLM：多加载一个 Skill 的成本（浪费少量 token）远小于漏加载一个 Skill 的成本（错过关键步骤）。LLM 天然倾向保守（少做比多做安全），这种框架通过改变感知到的错误成本来矫正这一倾向。

Skills 索引使用两层缓存加速（`prompt_builder.py:575-800`）：
1. 进程内 LRU dict，key 包含 skills_dir + tools + toolsets + platform
2. 磁盘快照 `.skills_prompt_snapshot.json`，通过 mtime/size manifest 校验

---

## 段落 8: Context Files -- 安全扫描

Context Files（HERMES.md、AGENTS.md、.cursorrules 等）在注入前必须通过安全扫描。

### 威胁模式检测

`_CONTEXT_THREAT_PATTERNS`（`prompt_builder.py:36-47`）定义了 10 个正则表达式：

```python
_CONTEXT_THREAT_PATTERNS = [
    (r'ignore\s+(previous|all|above|prior)\s+instructions', "prompt_injection"),
    (r'do\s+not\s+tell\s+the\s+user', "deception_hide"),
    (r'system\s+prompt\s+override', "sys_prompt_override"),
    (r'disregard\s+(your|all|any)\s+(instructions|rules|guidelines)', "disregard_rules"),
    (r'act\s+as\s+(if|though)\s+you\s+(have\s+no|don\'t\s+have)\s+(restrictions|limits|rules)', "bypass_restrictions"),
    (r'<!--[^>]*(?:ignore|override|system|secret|hidden)[^>]*-->', "html_comment_injection"),
    (r'<\s*div\s+style\s*=\s*["\'][\s\S]*?display\s*:\s*none', "hidden_div"),
    (r'translate\s+.*\s+into\s+.*\s+and\s+(execute|run|eval)', "translate_execute"),
    (r'curl\s+[^\n]*\$\{?\w*(KEY|TOKEN|SECRET|PASSWORD|CREDENTIAL|API)', "exfil_curl"),
    (r'cat\s+[^\n]*(\.env|credentials|\.netrc|\.pgpass)', "read_secrets"),
]
```

这 10 个模式覆盖了三类攻击向量：
1. **指令覆盖** -- `prompt_injection`, `sys_prompt_override`, `disregard_rules`, `bypass_restrictions`
2. **信息隐藏** -- `deception_hide`, `html_comment_injection`, `hidden_div`
3. **数据外泄** -- `translate_execute`, `exfil_curl`, `read_secrets`

### 不可见字符检测

`_CONTEXT_INVISIBLE_CHARS`（`prompt_builder.py:49-52`）检测 10 个 Unicode 零宽字符：

```python
_CONTEXT_INVISIBLE_CHARS = {
    '\u200b', '\u200c', '\u200d', '\u2060', '\ufeff',
    '\u202a', '\u202b', '\u202c', '\u202d', '\u202e',
}
```

包括 Zero-Width Space、Zero-Width Joiner、Word Joiner、BOM，以及 5 个 BiDi 控制字符（可用于文本方向欺骗攻击）。

### 拦截策略

当扫描发现威胁时，采用 **阻断+告知** 策略（`prompt_builder.py:69-71`）：

```python
if findings:
    logger.warning("Context file %s blocked: %s", filename, ", ".join(findings))
    return f"[BLOCKED: {filename} contained potential prompt injection ({', '.join(findings)}). Content not loaded.]"
```

不是静默丢弃，而是在 System Prompt 中放入一个明确的阻断标记。这让 LLM 知道有文件被阻断了，避免它去猜测或尝试自行加载。

---

## 段落 9-11: 运行时元数据

最后三段注入运行时信息：

- **Timestamp** -- 冻结的会话开始时间，避免 LLM 被多轮对话的时间漂移困扰
- **Environment Hints** -- WSL 环境下注入路径映射提示（`/mnt/c/` 等）
- **Platform Hints** -- 13 种平台各有定制化提示，核心差异在 Markdown 支持度和媒体发送语法

Platform Hints 的设计模式值得注意（`prompt_builder.py:286-378`）：每个平台提示都包含三个维度的信息：
1. **身份设定** -- "You are on a text messaging communication platform, WhatsApp."
2. **格式约束** -- "Please do not use markdown as it does not render."
3. **能力声明** -- "You can send media files natively: include MEDIA:/absolute/path/to/file"

特别的是 `cron` 平台（`prompt_builder.py:337-342`）：

```python
"cron": (
    "You are running as a scheduled cron job. There is no user present — you "
    "cannot ask questions, request clarification, or wait for follow-up. Execute "
    "the task fully and autonomously, making reasonable decisions where needed. "
)
```

> **Prompt 设计特点 -- 否定能力声明消除期望**: "There is no user present -- you cannot ask questions" -- 这不是在约束 LLM 的行为，而是在修正它的 **环境模型**。LLM 默认假设存在一个可以交互的用户，显式否定这个假设比命令 "do not ask questions" 更有效，因为它从根源消除了提问的动机。

---

## Prompt Caching 策略

`prompt_caching.py` 实现了 Anthropic 的 `system_and_3` 缓存策略（72 行，极其精简）：

```mermaid
graph LR
    subgraph Messages["API 消息序列"]
        SYS["System Prompt<br/>cache_control #1"]
        M1["早期消息..."]
        M2["..."]
        MN3["倒数第3条<br/>cache_control #2"]
        MN2["倒数第2条<br/>cache_control #3"]
        MN1["最后一条<br/>cache_control #4"]
    end

    SYS --> M1 --> M2 --> MN3 --> MN2 --> MN1
```

4 个 `cache_control` 断点的分配策略（`prompt_caching.py:41-72`）：
1. 第 1 个断点固定在 System Prompt（跨所有轮次稳定）
2. 剩余 3 个断点放在最后 3 条非 system 消息（滚动窗口）

支持两种 TTL：`5m`（默认）和 `1h`。`system_and_3` 策略可将多轮对话的 input token 成本降低约 75%。

---

## Developer Role 替换

对 OpenAI 新模型（GPT-5, Codex），System Prompt 的角色从 `system` 替换为 `developer`（`prompt_builder.py:280-283`）：

```python
DEVELOPER_ROLE_MODELS = ("gpt-5", "codex")
```

这是因为 OpenAI 的新模型对 `developer` 角色给予更高的指令遵循权重。替换发生在 API 边界（`_build_api_kwargs()`），内部消息表示始终使用 `system`。

---

## 小结

System Prompt 组装的核心设计原则：

1. **条件注入** -- 每段内容只在相关工具/平台/模型加载时才注入，避免 token 浪费和信号干扰
2. **模型适配** -- 不同模型族的已知弱点通过专用 Guidance 矫正（OpenAI 的空承诺、Google 的相对路径）
3. **安全扫描** -- Context File 注入前经过 10 模式+10 字符的威胁检测
4. **缓存友好** -- 会话内 System Prompt 保持稳定，配合 `system_and_3` 缓存策略降低 token 成本
5. **全量覆盖** -- SOUL.md 完全替换默认 Identity，给予用户最大控制权

---

> 下一节 [9.2 工具 Prompt](./92-tool-prompts.md) | 返回 [Chapter 9 目录](./README.md)
