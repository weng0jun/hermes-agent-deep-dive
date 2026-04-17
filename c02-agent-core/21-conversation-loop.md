# 2.1 对话循环 -- The Conversation Machine

> `run_conversation` 是 Hermes Agent 的心跳。每一次用户输入都启动这个方法，它在内部驱动一个 while 循环：调用 LLM、解析工具调用、执行工具、将结果注回对话历史、再次调用 LLM -- 直到模型给出最终文本回复或迭代预算耗尽。本节拆解这个循环的完整生命周期。

## 涉及的文件

| 文件 | 关键区域 | 职责 |
|------|---------|------|
| `run_agent.py:7703-8025` | `run_conversation` 方法签名 + 前置准备 | 入参处理、system prompt 缓存、预飞压缩 |
| `run_agent.py:8025-8050` | 主 while 循环头部 | 迭代控制、中断检测、预算消耗 |
| `run_agent.py:8237-8260` | 内部 retry 循环 | API 调用 + 错误重试（最多 3 次） |
| `run_agent.py:6862-7165` | `_execute_tool_calls` / `_concurrent` / `_sequential` | 工具调度与执行 |
| `run_agent.py:170-212` | `IterationBudget` 类 | 线程安全的迭代计数器 |
| `run_agent.py:214-237` | 并行工具安全判定常量 | `_NEVER_PARALLEL_TOOLS`、`_PARALLEL_SAFE_TOOLS`、`_MAX_TOOL_WORKERS` |

---

## 1. 循环的宏观结构

一次 `run_conversation` 调用的完整流程可以分为三个阶段：**前置准备**、**主循环**、**后处理**。

```mermaid
flowchart TD
    A["run_conversation(user_message)"] --> B["Phase 1: 前置准备"]
    B --> B1["消毒 surrogate 字符"]
    B1 --> B2["构建/复用 system prompt"]
    B2 --> B3["预飞压缩检查"]
    B3 --> B4["Plugin hook: pre_llm_call"]
    B4 --> C["Phase 2: 主循环"]
    
    C --> D{"api_call_count < 90\nAND budget.remaining > 0?"}
    D -- Yes --> E["检测中断请求"]
    E --> F["构建 API 请求"]
    F --> G["调用 LLM (retry loop, max 3)"]
    G --> H{"响应包含 tool_calls?"}
    H -- Yes --> I["执行工具 (并行或串行)"]
    I --> J["结果注回 messages"]
    J --> K["上下文压缩检查"]
    K --> D
    H -- No --> L["提取最终文本响应"]
    D -- No --> M["预算耗尽处理"]
    
    L --> N["Phase 3: 后处理"]
    M --> N
    N --> O["持久化会话"]
    O --> P["Plugin hook: post_llm_call"]
    P --> Q["返回结果 Dict"]
```

> **设计洞察 -- 双层循环架构**: 主循环的每一轮迭代内部还嵌套了一个 retry 循环（`while retry_count < max_retries`）。外层循环控制"任务是否完成"，内层循环控制"单次 API 调用是否成功"。这种分离意味着一次网络超时不会浪费掉已经完成的工具调用结果 -- 内层重试用相同的 messages 列表重发请求，外层则在工具执行后推进对话状态。

---

## 2. 前置准备：从用户消息到第一次 API 调用

### 2.1 System Prompt 缓存策略

System prompt 的构建成本不低（需要读取 SOUL.md、加载记忆、检测环境），但它在一个会话内几乎不变。Hermes 的策略是 **build-once, cache per session**：

```python
# file: run_agent.py:7858-7874 (教学化简化)
if self._cached_system_prompt is None:
    stored_prompt = None
    if conversation_history and self._session_db:
        session_row = self._session_db.get_session(self.session_id)
        if session_row:
            stored_prompt = session_row.get("system_prompt")

    if stored_prompt:
        # 续接会话 -- 复用完全相同的 system prompt
        # 确保 Anthropic prompt cache 前缀命中
        self._cached_system_prompt = stored_prompt
    else:
        # 新会话 -- 从头构建
        self._cached_system_prompt = self._build_system_prompt(system_message)
```

这里有一个关键的 Why：gateway 模式下每条用户消息都会创建一个新的 `AIAgent` 实例。如果每次都重建 system prompt，Anthropic 的 prompt caching（可减少 75% 输入成本）就无法命中，因为重建可能因磁盘上记忆文件变化而产生微小差异。从 session DB 恢复确保 **逐字节一致**。

### 2.2 预飞压缩

在进入主循环之前，系统会做一次"预飞检查"：

```python
# file: run_agent.py:7906-7955 (教学化简化)
if self.compression_enabled:
    _preflight_tokens = estimate_request_tokens_rough(
        messages,
        system_prompt=active_system_prompt,
        tools=self.tools,  # 工具 schema 可能占 20-30K tokens
    )

    if _preflight_tokens >= self.context_compressor.threshold_tokens:
        for _pass in range(3):  # 最多 3 轮压缩
            messages, active_system_prompt = self._compress_context(...)
            _preflight_tokens = estimate_request_tokens_rough(...)
            if _preflight_tokens < threshold:
                break
```

这解决了一个实际问题：用户切换到 context window 更小的模型时，已有的对话历史可能已经超标。等到 API 返回 400 再压缩不如提前动手，因为某些 Provider 的 400 错误会被 `error_classifier` 标记为不可重试的 `format_error`，直接终止请求。

> **设计洞察 -- token 估算包含工具 schema**: `estimate_request_tokens_rough` 不仅计算 messages，还计算 system prompt 和所有 tool schema 的 token 占用。这很重要：Hermes 注册了 51 个工具，工具 schema 本身就可能占用 20,000-30,000 tokens。如果只估算 messages，预飞检查会产生严重的假阴性。

---

## 3. 主循环：从 API 调用到工具执行

### 3.1 迭代预算

每个 Agent（包括子 Agent）都有自己的 `IterationBudget`：

```python
# file: run_agent.py:170-212
class IterationBudget:
    """线程安全的迭代计数器。

    父 Agent: max_total = max_iterations (默认 90)
    子 Agent: max_total = delegation.max_iterations (默认 50)
    execute_code 调用通过 refund() 退还迭代次数。
    """
    def __init__(self, max_total: int):
        self.max_total = max_total
        self._used = 0
        self._lock = threading.Lock()

    def consume(self) -> bool:
        with self._lock:
            if self._used >= self.max_total:
                return False
            self._used += 1
            return True

    def refund(self) -> None:
        with self._lock:
            if self._used > 0:
                self._used -= 1
```

主循环的退出条件是：

```python
# file: run_agent.py:8025
while (api_call_count < self.max_iterations
       and self.iteration_budget.remaining > 0) or self._budget_grace_call:
```

三层防护：
1. **api_call_count** -- 每轮循环递增的本地计数器
2. **iteration_budget.remaining** -- 线程安全的全局预算
3. **_budget_grace_call** -- 预算耗尽后给模型一次"最后机会"总结

### 3.2 中断机制

中断在循环头部检测：

```python
# file: run_agent.py:8030-8035
if self._interrupt_requested:
    interrupted = True
    break
```

`_interrupt_requested` 由外部调用 `agent.interrupt()` 设置（例如用户在 gateway 发了新消息）。中断会传播到子 Agent：

```python
# 中断传播路径:
# interrupt() → self._interrupt_requested = True
#             → for child in self._active_children: child.interrupt()
```

流式传输期间的中断更复杂：需要关闭正在读取 SSE 事件的 HTTP 连接。这在 2.4 节详述。

### 3.3 工具调度：并行 vs 串行

当 LLM 返回多个 tool_calls 时，系统必须决定是并行执行还是串行执行：

```python
# file: run_agent.py:214-236 (工具分类)
_NEVER_PARALLEL_TOOLS = frozenset({"clarify"})  # 交互式工具绝不并行

_PARALLEL_SAFE_TOOLS = frozenset({
    "read_file", "search_files", "session_search",
    "web_extract", "web_search", "vision_analyze",
    # ... 只读工具，无共享可变状态
})

_PATH_SCOPED_TOOLS = frozenset({"read_file", "write_file", "patch"})
# 文件工具在操作不同路径时可以并行

_MAX_TOOL_WORKERS = 8  # ThreadPoolExecutor 最大线程数
```

判定逻辑 (`_should_parallelize_tool_batch`) 的决策树：

```mermaid
flowchart TD
    A["tool_calls batch"] --> B{"len <= 1?"}
    B -- Yes --> S["串行"]
    B -- No --> C{"包含 NEVER_PARALLEL?"}
    C -- Yes --> S
    C -- No --> D{"所有工具都在 PARALLEL_SAFE?"}
    D -- Yes --> P["并行"]
    D -- No --> E{"只有 PATH_SCOPED 工具?"}
    E -- Yes --> F{"路径互不重叠?"}
    F -- Yes --> P
    F -- No --> S
    E -- No --> G{"包含 terminal 工具?"}
    G -- Yes --> H{"命令是否有破坏性?"}
    H -- Yes --> S
    H -- No --> P
    G -- No --> S
```

并行执行使用 `concurrent.futures.ThreadPoolExecutor(max_workers=8)` 并行提交，但在提交前会进行路径冲突检测 -- 两个 `write_file` 操作如果目标路径是同一个文件（或父子目录关系），会降级为串行。

> **设计洞察 -- 破坏性命令检测**: `_is_destructive_command` 使用正则匹配 `rm`、`git reset`、`sed -i`、`>` 重定向等模式。这是一个保守的启发式 -- 宁可串行化一个安全的命令，也不要并行化一个破坏性的命令。在多文件重构场景中，这种保守策略避免了两个并行 `patch` 调用同时修改同一个文件导致的冲突。

---

## 4. 工具结果注回与上下文压缩

工具执行完毕后，结果以 `role: "tool"` 消息的形式追加到 messages 列表：

```python
# 简化的注回流程
tool_result_msg = {
    "role": "tool",
    "content": result_content,       # 工具输出（可能很大）
    "tool_call_id": tool_call.id,    # 关联到对应的 tool_call
}
messages.append(tool_result_msg)
```

每次工具执行完毕、下一次 API 调用之前，都会检查上下文压缩：

```python
# file: run_agent.py (主循环内部，简化)
if self.compression_enabled and compressor.should_compress(prompt_tokens):
    messages, active_system_prompt = self._compress_context(messages, ...)
```

这确保对话永远不会因为工具输出（比如一个 `read_file` 返回了 2000 行代码）而爆掉 context window。压缩的细节在 2.3 节深入。

---

## 5. 预算耗尽与优雅终止

当 `iteration_budget` 耗尽时，系统不会立刻终止，而是：

1. **注入一条系统消息**，告知模型预算即将用完
2. **设置 `_budget_grace_call = True`**，允许一次"最后的 API 调用"
3. 如果模型在这次调用中返回了文本回复 -- 正常结束
4. 如果模型仍然返回 tool_calls -- 强制注入一条用户消息要求总结，再做一次调用

```python
# file: run_agent.py:8044-8048 (简化)
if self._budget_grace_call:
    self._budget_grace_call = False  # 消耗 grace，本轮后退出
elif not self.iteration_budget.consume():
    _turn_exit_reason = "budget_exhausted"
    # 注入预算耗尽消息，设置 grace call
```

这种 "grace call" 机制避免了对话在工具调用中途戛然而止 -- 模型至少有机会给用户一个进度汇报。

---

## 6. 错误恢复与 retry 循环

主循环的每一轮 API 调用都被包裹在一个独立的 retry 循环中：

```python
# file: run_agent.py:8237-8252 (简化)
max_retries = 3
retry_count = 0
max_compression_attempts = 3

while retry_count < max_retries:
    try:
        response = self._interruptible_api_call(api_kwargs)
        break  # 成功，退出 retry 循环
    except Exception as api_error:
        classified = classify_api_error(api_error, ...)
        # 根据 classified.reason 决定恢复策略
        # 详见 2.4 节
```

`classify_api_error` 返回一个 `ClassifiedError` 对象，包含结构化的恢复建议（`retryable`、`should_compress`、`should_rotate_credential`、`should_fallback`）。这比分散在 50 个 `if "rate limit" in str(error)` 中的字符串匹配可靠得多。

---

## 7. 返回值结构

`run_conversation` 始终返回一个 Dict：

```python
{
    "final_response": str,          # 模型的最终文本回复
    "messages": List[Dict],         # 完整的对话历史
    "api_calls": int,               # 本轮使用的 API 调用次数
    "completed": bool,              # 是否正常完成
    "interrupted": bool,            # 是否被中断
    "error": str | None,            # 错误信息（如果有）
    "usage": Dict | None,           # token 用量统计
    "partial": bool,                # 是否部分完成
}
```

这个统一的返回结构让上层调用者（CLI、gateway、batch runner）不需要关心对话循环内部发生了什么 -- 它们只需要检查 `completed` 和 `final_response`。

---

## 小结

`run_conversation` 的核心设计决策：

| 决策 | 选择 | 替代方案 | 理由 |
|------|------|---------|------|
| 循环控制 | 双层 (task loop + retry loop) | 单层 + 全局 retry | 避免网络错误丢失已完成的工具结果 |
| 工具执行 | 智能并行/串行决策 | 全串行 | 并行加速 (8 workers)，但安全第一 |
| 预算管理 | IterationBudget + grace call | 硬截断 | 模型有机会优雅总结 |
| System prompt | Build-once + session DB 缓存 | 每轮重建 | Anthropic prompt caching 命中率 |
| 预飞压缩 | 进入循环前主动检查 | 等 API 报错 | 某些 400 错误不可重试 |

---

> 下一节: [2.2 多模型抽象层](./22-model-abstraction.md)
> 返回: [Chapter 2 README](./README.md)
