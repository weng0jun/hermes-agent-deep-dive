# 0.6 端到端数据流 -- End-to-End Flow

> 一条用户消息从发送到 Agent 回复，经历了哪些环节？本节追踪完整路径：两条入口（CLI / Gateway）如何汇聚到 `AIAgent.run_conversation`，对话循环中每次迭代做了什么，以及 Memory 和 Skill 在何时被触发。

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `cli.py` | CLI 入口，创建 `AIAgent` 实例，在后台线程中调用 `run_conversation` |
| `gateway/run.py` | Gateway 入口，`_run_agent()` 在线程池中创建 `AIAgent` 并调用 `run_conversation` |
| `run_agent.py` | Agent 引擎核心，`AIAgent.run_conversation` 承载整个对话循环 |
| `run_agent.py :: _execute_tool_calls` | 工具调度入口，决定串行或并行执行 |
| `run_agent.py :: _invoke_tool` | 单工具调用，分发到内置工具或 `handle_function_call` |
| `agent/model_tools.py` | `handle_function_call` -- 工具注册表 dispatch |
| `agent/context_compressor.py` | 上下文压缩引擎 |

---

## 1. 两条入口路径

### CLI 路径

```
用户输入 → cli.py::process_message()
  → 在 daemon 线程中调用 self.agent.run_conversation()
  → 主线程监听 _interrupt_queue 等待中断信号
  → 线程结束后，结果写入 conversation_history
```

CLI 在 `_rebuild_agent()` 中创建 `AIAgent` 实例（约 40 个参数），每个 CLI 会话复用同一个 `AIAgent` 对象。用户每发一条消息，`run_conversation` 被调用一次，`conversation_history` 在调用间持续积累。

### Gateway 路径

```
平台消息 → gateway/run.py::_dispatch_message()
  → _run_agent() 在 asyncio 线程池中运行
  → 从 session_store 加载 history
  → 创建或复用 AIAgent（带 agent cache）
  → agent.run_conversation(message, history)
  → 结果写回 session_store + 发送到平台
```

Gateway 为每个 `session_key`（platform + chat_id）维护一个 `AIAgent` 缓存。复用的目的是保持 Anthropic prompt cache prefix 不变，避免每条消息重建 system prompt 导致缓存失效。

> **设计洞察 -- 入口分离，引擎统一**：无论消息来自终端命令行还是 Telegram/Discord/Slack 等 20 个平台，最终都汇聚到同一个 `AIAgent.run_conversation()` 方法。这种设计确保了 Agent 行为的一致性——相同的工具集、相同的记忆机制、相同的上下文压缩逻辑——而入口层只负责 I/O 适配和会话管理。

---

## 2. run_conversation 主循环详解

`run_conversation` 是一个 ~3000 行的方法，承载了从接收消息到返回响应的全部逻辑。以下是按执行顺序排列的关键阶段：

### 阶段 A：预处理

1. **输入清洗**：`_sanitize_surrogates()` 清除剪贴板粘贴带入的无效 UTF-8 代理字符
2. **重置计数器**：`_invalid_tool_retries`、`_empty_content_retries` 等全部归零
3. **Memory 周转判断**：根据 `_memory_nudge_interval` 递增 `_turns_since_memory`，达到阈值时设置 `_should_review_memory = True`
4. **迭代预算初始化**：`IterationBudget(max_iterations=90)`

### 阶段 B：System Prompt 与上下文准备

5. **System Prompt 缓存**：首轮从 `_build_system_prompt()` 构建并缓存到 `_cached_system_prompt`；后续轮次从 session DB 读取以保持 prefix cache 命中
6. **Preflight 压缩**：如果已有 history token 数超过阈值（`threshold_tokens`），在进入循环前先压缩，最多 3 轮
7. **Plugin pre_llm_call 钩子**：插件可注入额外上下文到用户消息
8. **Memory Prefetch**：`_memory_manager.prefetch_all(query)` 一次性检索外部记忆，缓存到 `_ext_prefetch_cache` 供循环内复用

### 阶段 C：主对话循环

```python
while (api_call_count < max_iterations          # 硬上限 90
       and iteration_budget.remaining > 0)      # 共享预算（含子 Agent）
       or _budget_grace_call:                   # 最后宽限调用
```

每次迭代执行：

9. **中断检查**：`_interrupt_requested` 为 True 则立即跳出
10. **Skill 迭代计数**：`_iters_since_skill += 1`，用于后续 skill 创建触发
11. **消息组装**：将 Memory prefetch 结果和 plugin 上下文注入当前轮用户消息（API 临时副本，不修改原始 history）
12. **System Prompt 拼装**：cached prompt + ephemeral prompt + prefill messages
13. **Prompt Cache 标注**：对 Claude 模型注入 `cache_control` breakpoints
14. **消息清洗**：`_sanitize_api_messages()` 修复孤立 tool results、规范化 whitespace
15. **API 调用**：优先走 streaming 路径（即使无消费者，也用于健康检测）
16. **响应解析**：提取 `content`、`tool_calls`、`finish_reason`

### 阶段 D：工具执行分支

当响应包含 `tool_calls` 时：

17. **Post-call 护栏**：`_cap_delegate_task_calls()` + `_deduplicate_tool_calls()`
18. **工具调度**：`_execute_tool_calls()` 判断是串行还是并行

```python
# 并行条件：所有工具为只读，或目标路径不重叠
if _should_parallelize_tool_batch(tool_calls):
    _execute_tool_calls_concurrent(...)   # ThreadPoolExecutor, max_workers=8
else:
    _execute_tool_calls_sequential(...)
```

19. **单工具分发**：`_invoke_tool()` 对内置工具（memory, todo, clarify, delegate_task）直接处理，其余走 `handle_function_call()` 进入 tools/registry dispatch
20. **预算退还**：若仅调用了 `execute_code`（程序化工具调用），退还本次迭代消耗
21. **上下文压缩检查**：根据 API 返回的真实 token 数判断是否需要中途压缩
22. **回到步骤 9**，进入下一次迭代

### 阶段 E：循环退出与后处理

当响应不含 `tool_calls`（纯文本回复）或预算耗尽时：

23. **提取最终响应**：如果模型在工具调用轮同时输出了文本内容，该内容被缓存为 `_last_content_with_tools` 作为 fallback
24. **Memory Sync**：`_memory_manager.sync_all()` 将本轮对话同步到外部记忆 provider
25. **Skill 触发判断**：若 `_iters_since_skill >= _skill_nudge_interval`（默认 10 次工具迭代），设置 `_should_review_skills = True`
26. **后台 Review**：`_spawn_background_review()` 在独立线程中执行 memory review 和 skill 创建，不阻塞响应返回
27. **Plugin on_session_end 钩子**：通知插件本轮结束

> **设计洞察 -- Memory/Skill 后置异步**：Memory sync 和 Skill 创建都在最终响应之后执行。Memory sync 是同步的（确保数据持久化），而 review/learn 是异步的（`_spawn_background_review`）。这种设计确保用户不会因为自我改进逻辑而等待更久——Agent 先回答，再在后台学习。

---

## 3. 完整序列图

```mermaid
sequenceDiagram
    participant U as User
    participant E as Entry (CLI/Gateway)
    participant A as AIAgent.run_conversation
    participant S as System Prompt Cache
    participant M as Memory Manager
    participant LLM as LLM API
    participant T as Tool Registry
    participant SK as Skill Store

    U->>E: 发送消息
    E->>A: run_conversation(message, history)

    A->>A: 清洗输入 + 重置计数器
    A->>M: prefetch_all(query)
    M-->>A: _ext_prefetch_cache

    A->>S: 获取/构建 system prompt
    S-->>A: cached_system_prompt

    A->>A: Preflight 压缩 (if tokens > threshold)

    loop 对话循环 (max 90 iterations)
        A->>A: 检查 interrupt
        A->>A: 组装 API 消息 (inject memory + plugin context)
        A->>LLM: streaming API call
        LLM-->>A: response (content + tool_calls?)

        alt 有 tool_calls
            A->>T: _execute_tool_calls (serial or parallel, max 8 workers)
            T-->>A: tool results
            A->>A: 压缩检查 + 继续循环
        else 纯文本响应
            A->>A: 提取 final_response, 跳出循环
        end
    end

    A->>M: sync_all(message, response)
    A->>A: 判断 skill/memory review 触发条件

    opt _should_review_memory or _should_review_skills
        A->>SK: _spawn_background_review (async)
    end

    A-->>E: result dict
    E-->>U: 最终响应
```

---

## 4. 具体例子：用户说"搜索最新 AI 论文并总结"

以 CLI 路径为例，追踪完整执行过程：

**Turn 1 -- 预处理阶段**

1. `cli.py::process_message("搜索最新 AI 论文并总结")` 启动 daemon 线程
2. `run_conversation` 初始化 `IterationBudget(90)`
3. Memory prefetch：从外部 provider 检索与 "AI 论文" 相关的历史上下文
4. System prompt 从缓存加载（非首轮）

**Iteration 1 -- 搜索决策**

5. 组装消息：system prompt + history + 用户消息（附 memory context）
6. LLM 返回：`tool_calls: [web_search(query="latest AI papers 2026")]`
7. `_execute_tool_calls` -> `_invoke_tool("web_search", ...)` -> `handle_function_call` -> `tools/registry.dispatch`
8. 搜索结果写入 messages

**Iteration 2 -- 深入阅读**

9. LLM 看到搜索结果，返回：`tool_calls: [read_url(url="https://arxiv.org/...")]`
10. 工具执行，页面内容写入 messages

**Iteration 3 -- 生成总结**

11. LLM 拥有足够上下文，返回纯文本总结 + 可能附带 `tool_calls: [memory(action="add", content="用户关注 AI 论文")]`
12. 因为 memory 是 housekeeping 工具，`_mute_post_response = True`，总结内容缓存到 `_last_content_with_tools`

**Iteration 4 -- Memory 写入**

13. 执行 `memory(action="add")`，结果写入 messages
14. LLM 返回空内容（housekeeping 完成），使用 `_last_content_with_tools` 作为最终响应

**后处理**

15. `_memory_manager.sync_all("搜索最新 AI 论文并总结", final_response)` -- 同步到外部 provider
16. 若 `_iters_since_skill >= 10`，触发 `_spawn_background_review` 在后台考虑创建新 skill
17. 结果返回 CLI，渲染给用户

整个过程使用了 4 次迭代（占预算 90 的 4.4%），耗时主要在 LLM API 调用和网页抓取。

---

## 5. 关键数字速查

| 参数 | 值 | 含义 |
|------|-----|------|
| `max_iterations` | 90 | 单轮对话工具调用迭代上限 |
| `_MAX_TOOL_WORKERS` | 8 | 并行工具执行线程数 |
| `_memory_nudge_interval` | 配置项 | 每 N 轮用户对话触发 memory review |
| `_skill_nudge_interval` | 10 | 每 10 次工具迭代触发 skill 创建检查 |
| `_memory_flush_min_turns` | 6 | 最少 6 轮对话后才允许 memory flush |
| `max_retries` (API) | 3 | 单次 API 调用最大重试次数 |
| `max_compression_attempts` | 3 | Preflight 压缩最大轮数 |

---

上一节 [0.5 网关与平台概览](./05-gateway-platforms-overview.md) | 返回 [Chapter 0](./README.md) | 下一章 [c01 启动与配置](../c01-bootstrap-config/README.md)
