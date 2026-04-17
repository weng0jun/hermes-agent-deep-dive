# 3.4 委托与子 Agent -- delegate_task 的隔离架构

> **定位**: 本节深入 Hermes 最复杂的工具 -- `delegate_task`。它不是简单的函数调用，而是一个完整的**子 Agent 生成器**：创建隔离的 AIAgent 实例，分配独立的终端会话和工具集，支持单任务和批量并行模式。核心问题是：如何在安全隔离的前提下实现 Agent 的自我分裂？

## 涉及的文件

| 文件 | 角色 | 行数 |
|------|------|------|
| `tools/delegate_tool.py` | 委托工具完整实现 | ~1100 |
| `run_agent.py` | AIAgent 类（被子 Agent 实例化） | ~10800 |
| `model_tools.py` | 工具定义获取（子 Agent 调用） | 577 |
| `toolsets.py` | DELEGATE_BLOCKED_TOOLS 所引用的 toolset 定义 | 656 |

---

## 1. 隔离模型：子 Agent 得到什么，不得到什么

每个子 Agent 是一个完整的 `AIAgent` 实例，但与父 Agent 严格隔离：

| 维度 | 子 Agent 获得 | 子 Agent 不获得 |
|------|-------------|---------------|
| **对话历史** | 全新空对话 | 父 Agent 的任何历史消息 |
| **终端会话** | 独立 task_id（独立工作目录） | 父 Agent 的终端状态 |
| **工具集** | 父 Agent 工具集的子集 | `DELEGATE_BLOCKED_TOOLS` 中的 5 个工具 |
| **system prompt** | 专门构建的任务 prompt | 父 Agent 的完整 system prompt |
| **Memory** | 无（`skip_memory=True`） | MEMORY.md / USER.md 内容 |
| **Skills** | 无（`skip_context_files=True`） | 父 Agent 加载的 Skills |
| **API credentials** | 继承或覆盖 | -- |
| **iteration budget** | 独立预算（默认 50） | 父 Agent 的剩余 budget |

```python
# file: tools/delegate_tool.py:348-377
child = AIAgent(
    base_url=effective_base_url,
    api_key=effective_api_key,
    model=effective_model,
    max_iterations=max_iterations,
    enabled_toolsets=child_toolsets,
    quiet_mode=True,
    ephemeral_system_prompt=child_prompt,
    skip_context_files=True,
    skip_memory=True,
    clarify_callback=None,
    session_db=getattr(parent_agent, '_session_db', None),
    parent_session_id=getattr(parent_agent, 'session_id', None),
    iteration_budget=None,  # fresh budget per subagent
)
child._delegate_depth = getattr(parent_agent, '_delegate_depth', 0) + 1
```

---

## 2. DELEGATE_BLOCKED_TOOLS：安全边界

五个工具被永久禁止在子 Agent 中使用：

```python
# file: tools/delegate_tool.py:32-38
DELEGATE_BLOCKED_TOOLS = frozenset([
    "delegate_task",   # no recursive delegation
    "clarify",         # no user interaction
    "memory",          # no writes to shared MEMORY.md
    "send_message",    # no cross-platform side effects
    "execute_code",    # children should reason step-by-step, not write scripts
])
```

每个禁止都有明确理由：

| 工具 | 禁止理由 |
|------|---------|
| `delegate_task` | 防止递归委托（但通过 `MAX_DEPTH=2` 也有兜底） |
| `clarify` | 子 Agent 不能向用户提问（无 UI 通道） |
| `memory` | 防止多个子 Agent 并发写入 MEMORY.md 导致冲突 |
| `send_message` | 防止子 Agent 在用户不知情的情况下发消息 |
| `execute_code` | 强制子 Agent 逐步推理，不走 PTC 捷径 |

> **设计洞察 -- 权限缩减原则**: 子 Agent 的工具集是父 Agent 工具集的**严格子集**。`_build_child_agent()` 中的交集操作（第 284 行）确保了这一点：`child_toolsets = [t for t in toolsets if t in parent_toolsets]`。即使 LLM 在 `delegate_task` 调用中指定了父 Agent 没有的 toolset，子 Agent 也不会获得额外权限。这遵循了最小权限原则。

---

## 3. 深度限制：MAX_DEPTH = 2

```python
# file: tools/delegate_tool.py:53
MAX_DEPTH = 2  # parent (0) -> child (1) -> grandchild rejected (2)
```

深度从 0 开始计数：

```
Parent Agent (depth=0) -> delegate_task -> Child Agent (depth=1) -> OK
Child Agent (depth=1)  -> delegate_task -> Grandchild (depth=2) -> REJECTED
```

```python
# file: tools/delegate_tool.py:646-653
depth = getattr(parent_agent, '_delegate_depth', 0)
if depth >= MAX_DEPTH:
    return json.dumps({
        "error": (
            f"Delegation depth limit reached ({MAX_DEPTH}). "
            "Subagents cannot spawn further subagents."
        )
    })
```

注意 `delegate_task` 同时出现在 `DELEGATE_BLOCKED_TOOLS`（第一道防线）和 `MAX_DEPTH` 检查（第二道防线）。双重防护：即使工具集过滤遗漏了 `delegate_task`，深度检查也会阻止无限递归。

---

## 4. 两种模式：单任务与批量并行

```mermaid
flowchart TD
    START["delegate_task()"] --> CHECK{"tasks 参数<br/>是否提供?"}

    CHECK -->|Yes| BATCH["批量模式"]
    CHECK -->|No| SINGLE["单任务模式"]

    SINGLE --> BUILD1["_build_child_agent(0, goal)"]
    BUILD1 --> RUN1["_run_single_child() 直接执行"]
    RUN1 --> RESULT["返回 results[]"]

    BATCH --> VALIDATE["验证 tasks 数量<br/><= max_concurrent_children"]
    VALIDATE --> LOOP["循环构建所有 child agents<br/>(主线程，线程安全)"]
    LOOP --> POOL["ThreadPoolExecutor<br/>(max_workers=max_children)"]
    POOL --> |"as_completed()"| COLLECT["收集结果，按 task_index 排序"]
    COLLECT --> RESULT
```

### 4.1 单任务模式

```python
# file: tools/delegate_tool.py:731-734
if n_tasks == 1:
    _i, _t, child = children[0]
    result = _run_single_child(0, _t["goal"], child, parent_agent)
    results.append(result)
```

单任务直接在当前线程执行，没有 ThreadPoolExecutor 开销。

### 4.2 批量并行模式

```python
# file: tools/delegate_tool.py:736-793
else:
    with ThreadPoolExecutor(max_workers=max_children) as executor:
        futures = {}
        for i, t, child in children:
            future = executor.submit(
                _run_single_child,
                task_index=i, goal=t["goal"],
                child=child, parent_agent=parent_agent,
            )
            futures[future] = i

        for future in as_completed(futures):
            entry = future.result()
            results.append(entry)
```

并行数量由 `delegation.max_concurrent_children` 配置控制（默认 3）：

```python
# file: tools/delegate_tool.py:56-79
_DEFAULT_MAX_CONCURRENT_CHILDREN = 3

def _get_max_concurrent_children() -> int:
    cfg = _load_config()
    val = cfg.get("max_concurrent_children")
    if val is not None:
        return max(1, int(val))
    env_val = os.getenv("DELEGATION_MAX_CONCURRENT_CHILDREN")
    if env_val:
        return max(1, int(env_val))
    return _DEFAULT_MAX_CONCURRENT_CHILDREN
```

配置优先级：`config.yaml > 环境变量 > 默认值`。

> **设计洞察 -- 构建与运行分离**: 所有子 Agent 的**构建**（`_build_child_agent`）在主线程完成（第 712-726 行），只有**运行**（`_run_single_child`）进入线程池。这是因为 `AIAgent()` 构造函数调用 `get_tool_definitions()`，会修改全局变量 `_last_resolved_tool_names`。在主线程顺序构建，然后在 finally 块中恢复全局状态，避免了并发修改全局变量的竞态条件。

---

## 5. 全局状态保护

`delegate_task` 面临一个棘手的全局状态问题：

```python
# file: model_tools.py:197
_last_resolved_tool_names: List[str] = []
```

这个全局变量记录了最后一次 `get_tool_definitions()` 返回的工具名列表，被 `execute_code` 使用来确定 sandbox 中可用的工具。当子 Agent 构造时调用 `get_tool_definitions()`，它会覆盖这个全局变量。

解法是**保存-构建-恢复**模式：

```python
# file: tools/delegate_tool.py:705-729
# 保存父 Agent 的工具名
import model_tools as _model_tools
_parent_tool_names = list(_model_tools._last_resolved_tool_names)

# 构建所有子 Agent（会覆盖全局变量）
children = []
try:
    for i, t in enumerate(task_list):
        child = _build_child_agent(...)
        child._delegate_saved_tool_names = _parent_tool_names
        children.append((i, t, child))
finally:
    # 恢复全局变量（即使构建失败也必须恢复）
    _model_tools._last_resolved_tool_names = _parent_tool_names
```

每个子 Agent 也在完成后恢复全局状态：

```python
# file: tools/delegate_tool.py:594-598
finally:
    import model_tools
    saved_tool_names = getattr(child, "_delegate_saved_tool_names", None)
    if isinstance(saved_tool_names, list):
        model_tools._last_resolved_tool_names = list(saved_tool_names)
```

---

## 6. 心跳机制：防止 Gateway 超时

子 Agent 执行期间，父 Agent 处于阻塞状态。Gateway 有**不活跃超时**机制 -- 如果父 Agent 长时间没有活动，Gateway 会终止它。心跳线程解决了这个问题：

```python
# file: tools/delegate_tool.py:439-468
_HEARTBEAT_INTERVAL = 30  # seconds

def _heartbeat_loop():
    while not _heartbeat_stop.wait(_HEARTBEAT_INTERVAL):
        if parent_agent is None:
            continue
        touch = getattr(parent_agent, '_touch_activity', None)
        if not touch:
            continue
        desc = f"delegate_task: subagent {task_index} working"
        # 从子 Agent 的活动跟踪器获取详情
        try:
            child_summary = child.get_activity_summary()
            child_tool = child_summary.get("current_tool")
            child_iter = child_summary.get("api_call_count", 0)
            if child_tool:
                desc = f"delegate_task: subagent running {child_tool} (iteration {child_iter}/{child_max})"
        except Exception:
            pass
        touch(desc)
```

每 30 秒触碰一次父 Agent 的活动时间戳，并附带子 Agent 当前正在执行的工具名和迭代进度。

---

## 7. 子 Agent 的 System Prompt

子 Agent 不使用父 Agent 的完整 system prompt，而是收到一个精简的任务导向 prompt：

```python
# file: tools/delegate_tool.py:90-122
def _build_child_system_prompt(goal, context=None, *, workspace_path=None):
    parts = [
        "You are a focused subagent working on a specific delegated task.",
        "",
        f"YOUR TASK:\n{goal}",
    ]
    if context and context.strip():
        parts.append(f"\nCONTEXT:\n{context}")
    if workspace_path:
        parts.append(f"\nWORKSPACE PATH:\n{workspace_path}\n...")
    parts.append(
        "\nComplete this task using the tools available to you. "
        "When finished, provide a clear, concise summary of:\n"
        "- What you did\n"
        "- What you found or accomplished\n"
        "- Any files you created or modified\n"
        "- Any issues encountered\n\n"
        "Important workspace rule: Never assume a repository lives at "
        "/workspace/... or any other container-style path..."
    )
    return "\n".join(parts)
```

workspace_path 通过 `_resolve_workspace_hint()` 从父 Agent 的环境中提取，防止子 Agent 猜测工作目录路径。

---

## 8. 工具集继承与裁剪

子 Agent 的工具集经过三层过滤：

```mermaid
flowchart TD
    PARENT["父 Agent 的 enabled_toolsets"]
    CALLER["LLM 指定的 toolsets 参数"]
    BLOCKED["DELEGATE_BLOCKED_TOOLS"]

    PARENT -->|"可用基线"| INTERSECT["取交集<br/>(子集不能超出父集)"]
    CALLER -->|"期望子集"| INTERSECT
    INTERSECT --> STRIP["_strip_blocked_tools()<br/>移除 delegation, clarify,<br/>memory, code_execution"]
    STRIP --> CHILD["子 Agent 最终工具集"]
```

```python
# file: tools/delegate_tool.py:283-291
if toolsets:
    # LLM 指定了 toolsets: 与父 Agent 取交集
    child_toolsets = _strip_blocked_tools([t for t in toolsets if t in parent_toolsets])
elif parent_agent and parent_enabled is not None:
    # 未指定: 继承父 Agent 的 toolsets
    child_toolsets = _strip_blocked_tools(parent_enabled)
else:
    # 回退默认
    child_toolsets = _strip_blocked_tools(DEFAULT_TOOLSETS)
```

`DEFAULT_TOOLSETS` 是最小安全集合：

```python
# file: tools/delegate_tool.py:82
DEFAULT_TOOLSETS = ["terminal", "file", "web"]
```

---

## 9. 凭证系统：Provider 继承与覆盖

子 Agent 的 API 凭证有两种来源：

1. **继承父 Agent**（默认）：使用父 Agent 的 API key, base_url, provider。
2. **配置覆盖**：通过 `config.yaml` 的 `delegation.provider` 或 `delegation.base_url` 指定不同的提供者。

```python
# file: tools/delegate_tool.py:848-934
def _resolve_delegation_credentials(cfg, parent_agent):
    configured_provider = str(cfg.get("provider") or "").strip() or None
    configured_base_url = str(cfg.get("base_url") or "").strip() or None

    if configured_base_url:
        # 直接 OpenAI-compatible endpoint
        return {"model": ..., "provider": "custom", "base_url": configured_base_url, ...}

    if not configured_provider:
        # 无覆盖 -- 继承父 Agent
        return {"model": None, "provider": None, "base_url": None, "api_key": None, ...}

    # Provider 配置 -- 通过 runtime provider 系统解析完整凭证
    from hermes_cli.runtime_provider import resolve_runtime_provider
    runtime = resolve_runtime_provider(requested=configured_provider)
    return {"model": ..., "provider": runtime["provider"], "base_url": runtime["base_url"], ...}
```

这使得一个典型的部署模式成为可能：**父 Agent 使用高端模型（如 Claude），子 Agent 使用低成本模型（如 OpenRouter 上的开源模型）**，通过 `config.yaml` 一行配置实现。

### 9.1 凭证池共享

当子 Agent 与父 Agent 使用同一 provider 时，共享凭证池（credential pool）以实现跨 Agent 的密钥轮换：

```python
# file: tools/delegate_tool.py:816-845
def _resolve_child_credential_pool(effective_provider, parent_agent):
    parent_pool = getattr(parent_agent, "_credential_pool", None)
    if parent_pool is not None and effective_provider == parent_provider:
        return parent_pool  # 共享池
    # 不同 provider -> 尝试加载该 provider 自己的池
    from agent.credential_pool import load_pool
    pool = load_pool(effective_provider)
    return pool if pool and pool.has_credentials() else None
```

---

## 10. 结果结构与工具追踪

每个子 Agent 完成后返回结构化结果：

```python
# file: tools/delegate_tool.py:549-566
entry = {
    "task_index": task_index,
    "status": status,           # "completed" | "failed" | "interrupted"
    "summary": summary,         # 子 Agent 的最终响应文本
    "api_calls": api_calls,     # LLM API 调用次数
    "duration_seconds": duration,
    "model": _model,
    "exit_reason": exit_reason,  # "completed" | "max_iterations" | "interrupted"
    "tokens": {
        "input": _input_tokens,
        "output": _output_tokens,
    },
    "tool_trace": tool_trace,   # [{tool, args_bytes, result_bytes, status}, ...]
}
```

`tool_trace` 是子 Agent 执行过的所有工具调用的摘要（不含完整结果），让父 Agent 了解子 Agent"做了什么"而不需要看到中间数据。

> **设计洞察 -- 上下文隔离的价值**: delegate_task 的核心价值不仅是并行执行，更是**上下文隔离**。父 Agent 只看到 delegation 调用和返回的 summary，子 Agent 的中间 tool calls 和 reasoning 永远不会进入父 Agent 的上下文窗口。对于涉及大量文件读取或搜索结果的任务，这种隔离可以节省数万 tokens 的上下文空间。

---

## 11. 中断传播

当用户中断父 Agent 时，中断需要传播到正在运行的子 Agent：

```python
# file: tools/delegate_tool.py:389-396
# 注册子 Agent 到父 Agent 的活跃子列表
if hasattr(parent_agent, '_active_children'):
    lock = getattr(parent_agent, '_active_children_lock', None)
    if lock:
        with lock:
            parent_agent._active_children.append(child)
    else:
        parent_agent._active_children.append(child)
```

父 Agent 在收到中断信号时会遍历 `_active_children` 列表，通知每个子 Agent 停止。子 Agent 完成后从列表中移除（第 601-612 行的 finally 块）。

---

## 12. 资源清理

子 Agent 完成后必须清理所有资源：

```python
# file: tools/delegate_tool.py:614-621
finally:
    # Close tool resources (terminal sandboxes, browser daemons,
    # background processes, httpx clients) so subagent subprocesses
    # don't outlive the delegation.
    try:
        if hasattr(child, 'close'):
            child.close()
    except Exception:
        logger.debug("Failed to close child agent after delegation")
```

`child.close()` 会关闭终端沙箱、浏览器守护进程、后台进程和 HTTP 客户端，确保子 Agent 的子进程不会在委托结束后继续运行。

---

## 架构全景

```mermaid
sequenceDiagram
    participant P as Parent Agent
    participant DT as delegate_task()
    participant C1 as Child Agent 1
    participant C2 as Child Agent 2
    participant HB as Heartbeat Thread

    P->>DT: delegate_task(tasks=[{goal1}, {goal2}])
    DT->>DT: 深度检查 (depth < MAX_DEPTH)
    DT->>DT: 保存 _parent_tool_names

    DT->>C1: _build_child_agent(0) [主线程]
    DT->>C2: _build_child_agent(1) [主线程]
    DT->>DT: 恢复 _parent_tool_names

    par ThreadPoolExecutor
        DT->>C1: _run_single_child(0)
        DT->>C2: _run_single_child(1)
    end

    activate HB
    Note over HB: 每 30s 触碰<br/>parent._touch_activity

    C1->>C1: run_conversation() [独立对话循环]
    C2->>C2: run_conversation() [独立对话循环]

    C1-->>DT: {status, summary, tool_trace, tokens}
    C2-->>DT: {status, summary, tool_trace, tokens}
    deactivate HB

    DT->>DT: 按 task_index 排序结果
    DT-->>P: JSON {results: [...], total_duration_seconds}
```

---

## 小结

`delegate_task` 是 Hermes 工具系统中最复杂的单个工具，它将 Agent 从单线程实体扩展为可分裂的并行系统。核心设计原则：

1. **严格隔离** -- 子 Agent 得到全新对话、独立终端、受限工具集，不能触及父 Agent 的 memory 和用户交互。
2. **权限缩减** -- 5 个危险工具永久禁止，toolset 取交集保证子集关系，`MAX_DEPTH=2` 防止递归。
3. **全局状态保护** -- `_last_resolved_tool_names` 的保存-恢复模式，构建在主线程序列化执行。
4. **资源生命周期** -- 心跳防超时、中断传播、强制清理，确保子 Agent 不泄漏资源。
5. **凭证灵活性** -- 子 Agent 可以继承父 Agent 凭证，也可以通过配置切换到低成本模型。

---

| 上一节 | 本章 README |
|--------|------------|
| [3.3 工具集系统](./33-toolset-system.md) | [Chapter 3 README](./README.md) |

| 上一章 | 下一章 |
|--------|--------|
| [Chapter 2: Agent 引擎](../c02-agent-core/README.md) | [Chapter 4: Skills 与学习](../c04-skills-learning/README.md) |
