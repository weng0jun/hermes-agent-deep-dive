# 9.2 工具 Prompt 设计

> **定位**: 本节分析 Hermes Agent 51 个工具的 schema.description 设计原则，以及子 Agent（delegate_tool）的 System Prompt 构建。工具 description 是 LLM 决定 "何时调用哪个工具、传什么参数" 的唯一依据，其措辞质量直接影响 Agent 的行为正确性。

## 涉及的文件

| 文件 | 角色 | 行数 |
|------|------|------|
| `tools/delegate_tool.py` | 子 Agent Prompt 构建 + delegate_task schema | 1,103 |
| `tools/memory_tool.py` | memory 工具 schema（含行为引导） | ~550 |
| `tools/session_search_tool.py` | session_search 工具 schema（含搜索语法教学） | ~540 |
| `tools/skills_tool.py` | skills_list / skill_view / skill_manage schema | ~1,280 |
| `agent/prompt_builder.py` | TOOL_USE_ENFORCEMENT_GUIDANCE | 1,037 |

---

## Tool Description 的三层结构

分析 Hermes 的工具 description，可以发现一个一致的三层结构模式：

```mermaid
graph TB
    subgraph Description["工具 Description 三层结构"]
        L1["第一层: 核心功能 (What)<br/>一句话说明工具做什么"]
        L2["第二层: 使用场景 (When)<br/>何时应该/不应该使用"]
        L3["第三层: 操作指南 (How)<br/>参数约束、注意事项、模式"]
    end

    L1 --> L2 --> L3

    style L1 fill:#e8f5e9
    style L2 fill:#fff3e0
    style L3 fill:#e3f2fd
```

以 `delegate_task` 为例（`delegate_tool.py:965-990`）：

**第一层 (What)**: "Spawn one or more subagents to work on tasks in isolated contexts."

**第二层 (When)**:
```
WHEN TO USE delegate_task:
- Reasoning-heavy subtasks (debugging, code review, research synthesis)
- Tasks that would flood your context with intermediate data
- Parallel independent workstreams

WHEN NOT TO USE (use these instead):
- Mechanical multi-step work -> use execute_code
- Single tool call -> just call the tool directly
- Tasks needing user interaction -> subagents cannot use clarify
```

**第三层 (How)**:
```
IMPORTANT:
- Subagents have NO memory of your conversation. Pass all relevant
  info via the 'context' field.
- Subagents CANNOT call: delegate_task, clarify, memory, send_message, execute_code.
```

> **Prompt 设计特点 -- 正反示例的对称引导**: `delegate_task` 同时列出 "WHEN TO USE" 和 "WHEN NOT TO USE"，并为 "不应使用" 的场景明确指出替代方案。这种 **对称引导** 解决了 LLM 工具选择中最常见的问题 -- 它不是不知道该用哪个工具，而是倾向于使用最近见过或最复杂的工具。通过显式列出替代路径，Prompt 在 LLM 的决策空间中建立了 **分流点**。

---

## 行为引导型 Description: memory 工具

`memory` 工具的 description 是所有工具中最长、最精细的之一（`memory_tool.py:486-508`）：

```python
"description": (
    "Save durable information to persistent memory that survives across sessions. "
    "Memory is injected into future turns, so keep it compact and focused on facts "
    "that will still matter later.\n\n"
    "WHEN TO SAVE (do this proactively, don't wait to be asked):\n"
    "- User corrects you or says 'remember this' / 'don't do that again'\n"
    "- User shares a preference, habit, or personal detail\n"
    "- You discover something about the environment\n"
    "- You learn a convention, API quirk, or workflow specific to this user's setup\n"
    "- You identify a stable fact that will be useful again in future sessions\n\n"
    "PRIORITY: User preferences and corrections > environment facts > procedural knowledge. "
    "The most valuable memory prevents the user from having to repeat themselves.\n\n"
    "Do NOT save task progress, session outcomes, completed-work logs...\n"
    ...
)
```

这段 description 的设计包含几个关键技巧：

### 主动性锚定

"do this proactively, don't wait to be asked" -- 直接修改 LLM 的默认行为模式。LLM 天然倾向被动（等用户指示），这句话将 memory 保存从 "被动响应" 提升为 "主动观察"。

### 触发场景枚举

列举了 5 个具体的触发场景，每个都是一个 **可识别的对话模式**。LLM 在处理对话时可以将当前上下文与这些模式匹配，而不需要自己推断 "何时该保存记忆"。

### 优先级声明

"User preferences and corrections > environment facts > procedural knowledge" -- 建立了一个三级优先级。这解决了一个实际问题：当记忆空间有限时，LLM 需要知道哪些信息更值得保存。

### 反模式排除

"Do NOT save task progress, session outcomes, completed-work logs" -- 明确列出不应保存的内容类型，并指向替代工具（session_search）。

> **Prompt 设计特点 -- 价值函数的自然语言表达**: "The most valuable memory prevents the user from having to repeat themselves" -- 这一句话本质上定义了一个 **价值函数**：memory 的价值 = 减少用户未来重复说明的次数。这种表述方式比规则列表更有泛化能力，LLM 可以用它来评估任何潜在记忆项的价值。

---

## 搜索语法教学型 Description: session_search 工具

`session_search` 的 description 包含了 FTS5 搜索语法教学（`session_search_tool.py:494-516`）：

```python
"Search syntax: keywords joined with OR for broad recall (elevenlabs OR baseten OR funding), "
"phrases for exact match (\"docker networking\"), boolean (python NOT java), prefix (deploy*). "
"IMPORTANT: Use OR between keywords for best results — FTS5 defaults to AND which misses "
"sessions that only mention some terms."
```

这段设计体现了两个原则：

1. **嵌入式教学** -- 在工具 description 中直接教授搜索语法，而不是依赖 LLM 的先验知识。LLM 知道 SQL 但不一定知道 FTS5 的默认行为。
2. **反直觉行为预警** -- "FTS5 defaults to AND which misses sessions that only mention some terms" -- 显式指出系统的反直觉默认行为，避免 LLM 使用看似合理但实际效果差的查询模式。

---

## 子 Agent 的 Prompt 构建

`_build_child_system_prompt()`（`delegate_tool.py:90-122`）为每个子 Agent 构建一个精简的 System Prompt：

```python
def _build_child_system_prompt(
    goal: str,
    context: Optional[str] = None,
    *,
    workspace_path: Optional[str] = None,
) -> str:
    parts = [
        "You are a focused subagent working on a specific delegated task.",
        "",
        f"YOUR TASK:\n{goal}",
    ]
    if context and context.strip():
        parts.append(f"\nCONTEXT:\n{context}")
    if workspace_path and str(workspace_path).strip():
        parts.append(
            "\nWORKSPACE PATH:\n"
            f"{workspace_path}\n"
            "Use this exact path for local repository/workdir operations "
            "unless the task explicitly says otherwise."
        )
    parts.append(
        "\nComplete this task using the tools available to you. "
        "When finished, provide a clear, concise summary of:\n"
        "- What you did\n"
        "- What you found or accomplished\n"
        "- Any files you created or modified\n"
        "- Any issues encountered\n\n"
        "Important workspace rule: Never assume a repository lives at /workspace/... "
        "or any other container-style path unless the task/context explicitly gives that path. "
        ...
    )
```

### 设计对比: 父 Agent vs 子 Agent Prompt

| 维度 | 父 Agent System Prompt | 子 Agent System Prompt |
|------|----------------------|----------------------|
| Identity | 完整人格 (SOUL.md / DEFAULT_AGENT_IDENTITY) | 最简角色 ("a focused subagent") |
| Memory | 注入 MEMORY.md + USER.md | 无（`skip_memory=True`） |
| Skills | 完整 Skills 索引 | 无（`skip_context_files=True`） |
| Context Files | HERMES.md / AGENTS.md / .cursorrules | 无 |
| 工具引导 | MEMORY_GUIDANCE, SKILLS_GUIDANCE 等 | 无 |
| 任务约束 | 开放式 | 明确的 goal + context |
| 输出格式 | 自由格式 | 结构化摘要（4 项清单） |

```mermaid
graph TB
    subgraph Parent["父 Agent System Prompt (~2000+ tokens)"]
        PI["Identity + Memory + Skills + Context + Platform + ..."]
    end

    subgraph Child["子 Agent System Prompt (~200 tokens)"]
        CI["Role + Task + Context + Output Format"]
    end

    Parent -->|"delegate_task(goal, context)"| Child
    Child -->|"summary JSON"| Parent

    style Parent fill:#e3f2fd
    style Child fill:#fff3e0
```

> **Prompt 设计特点 -- 子 Agent 的极简主义**: 子 Agent 的 Prompt 故意省略了父 Agent 的所有 "装饰层"（Memory、Skills、Context Files、Platform Hints）。这不是偷懒，而是 **上下文隔离** 的设计意图。子 Agent 的任务是明确的、自包含的，注入过多上下文反而会分散注意力。同时，子 Agent 无法访问 memory 和 clarify 工具（`DELEGATE_BLOCKED_TOOLS`），所以相关的 Guidance 也无需注入。

### 工作路径提示

```python
"Important workspace rule: Never assume a repository lives at /workspace/... "
"or any other container-style path unless the task/context explicitly gives that path. "
"If no exact local path is provided, discover it first before issuing git/workdir-specific commands."
```

这一条规则来自实际踩坑经验 -- 许多 LLM 在代码任务中默认假设 `/workspace/` 路径（来自训练数据中大量的 Docker/容器环境上下文）。显式否定这个假设并要求 "discover it first" 是一种 **先验偏差矫正**。

---

## TOOL_USE_ENFORCEMENT_GUIDANCE: 全局工具使用纪律

这段 Guidance 在 System Prompt 层面注入（见 9.1），但其核心作用是约束 LLM 对所有工具的使用行为。关键措辞分析（`prompt_builder.py:173-186`）：

```
"Every response should either (a) contain tool calls that make progress, or
(b) deliver a final result to the user. Responses that only describe intentions
without acting are not acceptable."
```

这是一个 **穷举式行为分类** -- 把所有合法响应归为两类（工具调用 OR 最终结果），然后显式排除第三类（纯意图描述）。比简单说 "always use tools" 更精确，因为它允许最终回复不包含工具调用。

### OpenAI Mandatory Tool Use 清单

`OPENAI_MODEL_EXECUTION_GUIDANCE` 中的 `<mandatory_tool_use>` 段落（`prompt_builder.py:208-219`）列出了 LLM 必须使用工具而非 "心算" 的具体场景：

```
NEVER answer these from memory or mental computation — ALWAYS use a tool:
- Arithmetic, math, calculations -> use terminal or execute_code
- Hashes, encodings, checksums -> use terminal
- Current time, date, timezone -> use terminal
- System state: OS, CPU, memory, disk, ports, processes -> use terminal
- File contents, sizes, line counts -> use read_file, search_files, or terminal
- Git history, branches, diffs -> use terminal
- Current facts (weather, news, versions) -> use web_search
```

这段 Prompt 的设计洞察是：LLM 最危险的幻觉不是承认 "我不知道"，而是 **自信地给出错误的计算结果或过时的事实**。通过枚举 "容易幻觉的领域"，Prompt 将这些领域从 LLM 的 "可以回忆" 区域移到 "必须查询" 区域。

> **Prompt 设计特点 -- 模型环境分离**: "Your memory and user profile describe the USER, not the system you are running on." -- 这是一个微妙但关键的区分。LLM 倾向于混淆 "用户描述自己的环境" 和 "当前执行环境"。例如，用户说 "我用 macOS"，但 Agent 运行在 WSL 上。这句话显式建立了 **用户上下文** 和 **执行上下文** 的边界。

---

## 参数级别的 Description 设计

工具不仅有顶层 description，每个参数也有 description。以 `delegate_task` 的 `context` 参数为例（`delegate_tool.py:1004-1009`）：

```python
"context": {
    "type": "string",
    "description": (
        "Background information the subagent needs: file paths, "
        "error messages, project structure, constraints. The more "
        "specific you are, the better the subagent performs."
    ),
},
```

"The more specific you are, the better the subagent performs" -- 这不是对 LLM 说的 "规则"，而是一个 **激励声明**。LLM 倾向于在参数中传递简短的摘要，这句话通过建立 "详细 = 更好结果" 的因果关系来激励更详细的参数传递。

---

## 小结

工具 Prompt 设计的核心原则：

1. **三层结构** -- What（功能）/ When（场景）/ How（操作），从抽象到具体
2. **正反对称** -- 同时列出应该使用和不应该使用的场景，提供替代路径
3. **触发模式枚举** -- 用具体的对话模式替代抽象规则，提高匹配率
4. **反直觉预警** -- 显式指出系统的反直觉默认行为（FTS5 的 AND 默认、/workspace 路径假设）
5. **子 Agent 极简** -- 隔离上下文，只保留任务相关信息
6. **激励声明** -- 用因果关系（详细 = 更好）替代硬性规则

---

> 上一节 [9.1 System Prompt 组装](./91-system-prompt-assembly.md) | 下一节 [9.3 上下文与记忆 Prompt](./93-context-memory-prompts.md) | 返回 [Chapter 9 目录](./README.md)
