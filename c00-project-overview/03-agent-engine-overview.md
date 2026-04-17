# 0.3 Agent 引擎概览 -- The Conversation Engine

> **定位**: 本节聚焦 `run_agent.py` 中的 `AIAgent` 类 -- 整个系统最核心的运行时引擎。它负责接收用户消息、组装 System Prompt、调用 LLM、调度工具执行，并在迭代中推进对话直至任务完成。理解这个引擎，就理解了 Hermes Agent "思考-行动-观察"循环的全貌。

## 涉及的文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `run_agent.py` | 10,829 | Agent 引擎主体，包含 `AIAgent` 类和所有对话循环逻辑 |
| `agent/prompt_builder.py` | ~400 | System Prompt 各层组件的无状态构建函数 |
| `agent/context_compressor.py` | ~350 | 上下文窗口压缩（有损摘要） |
| `agent/model_metadata.py` | ~200 | 模型上下文长度、token 估算 |
| `agent/retry_utils.py` | ~150 | API 调用重试与退避策略 |
| `agent/error_classifier.py` | ~100 | 错误分类（可重试 vs 不可重试） |

---

## 1. AIAgent: 60+ 参数的初始化

`AIAgent.__init__()` 从第 550 行开始，接受超过 60 个参数。这些参数可以分为五个功能组：

| 参数组 | 典型参数 | 作用 |
|--------|---------|------|
| **模型连接** | `base_url`, `api_key`, `model`, `provider` | 决定调用哪个 LLM 以及通过哪条路由 |
| **执行约束** | `max_iterations=90`, `tool_delay=1.0`, `enabled_toolsets` | 控制 Agent 的行为边界 |
| **回调钩子** | `tool_progress_callback`, `stream_delta_callback`, `clarify_callback` 等 10+ 个 | 与上层平台（CLI / Gateway / TUI）的事件通信 |
| **会话状态** | `session_id`, `session_db`, `conversation_history`, `prefill_messages` | 跨轮对话的状态持久化与恢复 |
| **高级特性** | `reasoning_config`, `fallback_model`, `checkpoints_enabled` | 推理控制、模型降级、文件快照 |

`max_iterations = 90` (第 561 行) 是默认的工具调用迭代上限。这个数字在 subagent 之间共享 -- 通过 `IterationBudget` 对象跟踪已消耗的迭代次数，防止子任务耗尽父 Agent 的预算。

> **设计洞察 -- 每消息一实例**: Gateway 模式下每条用户消息都创建一个新的 `AIAgent` 实例。这意味着实例级状态会重置，因此上下文压缩冷却计时器等需要跨实例生存的状态被提升为类变量（`_context_pressure_last_warned: dict`, `_CONTEXT_PRESSURE_COOLDOWN = 300` 秒）。

---

## 2. 对话循环: run_conversation()

`run_conversation()` (第 7703 行) 是引擎的主入口。一次调用代表一轮用户交互（可能包含数十次 LLM 调用和工具执行）。

### 2.1 进入循环前的准备

```
用户消息 → 输入清洗 → 状态重置 → System Prompt 构建/缓存 → 预飞压缩检查 → 插件钩子
```

关键步骤：

1. **输入清洗** -- `_sanitize_surrogates()` 移除剪贴板粘贴中的孤立代理对字符
2. **重试计数器归零** -- 每轮重置 `_invalid_tool_retries`, `_empty_content_retries` 等 8 个计数器
3. **System Prompt 缓存** -- 首轮构建、后续复用。继续会话时从 SQLite 加载存储的 prompt，避免重建导致 Anthropic prefix cache 失效
4. **预飞压缩** -- 如果加载的历史已超出模型上下文阈值，最多执行 3 轮压缩

### 2.2 主循环

主循环位于第 8025 行，核心条件：

```python
while (api_call_count < self.max_iterations
       and self.iteration_budget.remaining > 0) or self._budget_grace_call:
```

每次迭代的流程：

1. **中断检查** -- 用户发送新消息时可中断当前循环
2. **预算消耗** -- `IterationBudget.consume()` 扣减一次，耗尽时给予最后一次"grace call"
3. **消息注入** -- 将外部 memory prefetch 和插件上下文注入当前 user message（仅 API 时注入，不修改原始消息）
4. **LLM 调用** -- 发送 messages + system prompt + tools schema 到模型 API
5. **响应处理** -- 解析 assistant 回复，区分纯文本响应 vs 工具调用
6. **工具执行** -- 如果有 tool_calls，调度执行并将结果追加到 messages
7. **上下文压缩** -- 如果 token 数接近上限，触发中间轮次的有损摘要
8. **循环判断** -- 如果 assistant 没有请求工具调用，循环结束；否则继续

---

## 3. System Prompt 的七层组装

`_build_system_prompt()` (第 3121 行) 将多个来源的信息组装为一个完整的 System Prompt。每一层按顺序拼接：

```
Layer 1: Agent 身份   -- SOUL.md (用户自定义人格) 或 DEFAULT_AGENT_IDENTITY (内置)
Layer 2: 用户/网关指令 -- system_message 参数传入的额外指令
Layer 3: 持久记忆     -- memory store 和 USER.md 的冻结快照
Layer 4: 外部记忆     -- memory_manager 插件提供的上下文块
Layer 5: 技能索引     -- 当 skills 工具加载时，注入可用技能的目录
Layer 6: 上下文文件   -- AGENTS.md, .cursorrules 等项目级配置
Layer 7: 运行时元数据 -- 当前日期时间、Session ID、模型名称、平台格式提示
```

此外还有条件注入层：

- **工具行为引导** -- 当特定工具（memory, session_search, skill_manage）注册时，注入对应的使用指南
- **工具执行强制** -- 对特定模型（Gemini, GPT）注入"实际调用工具而非描述意图"的纪律性提示
- **模型特定指导** -- Google 模型注入操作规范，OpenAI 模型注入执行纪律

> **设计洞察 -- Prompt 缓存友好**: System Prompt 在会话首轮构建后缓存于 `_cached_system_prompt`，后续轮次直接复用。即使 memory 在会话中被修改，也不会触发 System Prompt 重建 -- 因为模型自己写入了这些记忆，它已经"知道"了。这确保了 Anthropic API 的 prefix cache 命中率最大化。只有上下文压缩事件会使缓存失效并触发重建。

---

## 4. 并行工具调度

当 LLM 返回多个 tool_calls 时，引擎需要决定串行还是并行执行。

### 4.1 安全性判断

`_should_parallelize_tool_batch()` (第 267 行) 实现了一套保守的并行安全检查：

| 规则 | 说明 |
|------|------|
| 单个调用 | 直接串行，无需判断 |
| 包含 `_NEVER_PARALLEL_TOOLS` | 强制串行（terminal, delegate_task 等有副作用的工具） |
| 路径作用域工具 | `read_file`, `write_file`, `patch` -- 检查目标路径是否重叠 |
| `_PARALLEL_SAFE_TOOLS` | web_search 等只读工具可安全并行 |
| 参数解析失败 | 降级为串行 |

### 4.2 并行执行

`_execute_tool_calls_concurrent()` (第 6959 行) 使用 `ThreadPoolExecutor`：

```python
max_workers = min(num_tools, _MAX_TOOL_WORKERS)  # _MAX_TOOL_WORKERS = 8
with concurrent.futures.ThreadPoolExecutor(max_workers=max_workers) as executor:
    # 提交所有工具调用
    # 收集结果（保持原始顺序）
    # 追加到 messages
```

并行执行前还会检查中断标志 -- 如果用户已发送新消息，所有待执行的工具调用会被标记为 cancelled 并跳过。

### 4.3 工具路由

`_invoke_tool()` (第 6885 行) 是统一的工具路由器。它区分两类工具：

- **Agent 级工具** -- `todo`, `memory`, `session_search`, `clarify`, `delegate_task` -- 直接在 Agent 内部处理
- **注册表工具** -- 通过 `handle_function_call()` 分发到 `tools/registry.py` 中注册的工具实现

---

## 5. 上下文压缩机制

当对话 token 数逼近模型上下文窗口时，`ContextCompressor` (第 60 行, `agent/context_compressor.py`) 启动有损压缩。

### 压缩算法

```
Step 1: 修剪旧工具结果（无需 LLM，纯规则替换）
Step 2: 保护头部消息（system prompt + 首轮对话）
Step 3: 保护尾部消息（按 token 预算，保留最近 ~20K tokens）
Step 4: 用辅助模型摘要中间轮次（结构化模板，含 Resolved/Pending 追踪）
Step 5: 迭代更新 -- 后续压缩在前一次摘要基础上增量更新
```

关键常量：

| 常量 | 值 | 含义 |
|------|----|------|
| `_MIN_SUMMARY_TOKENS` | 2,000 | 摘要最小 token 数 |
| `_SUMMARY_RATIO` | 0.20 | 被压缩内容的 20% 分配给摘要 |
| `_SUMMARY_TOKENS_CEILING` | 12,000 | 摘要 token 上限 |
| `_SUMMARY_FAILURE_COOLDOWN_SECONDS` | 600 | 压缩失败后的冷却时间 |

摘要结果使用特殊前缀标记（`SUMMARY_PREFIX`），明确告知模型：这是来自前一个上下文窗口的背景参考，不是需要执行的活跃指令。

---

## 6. 一轮对话的完整生命周期

```mermaid
sequenceDiagram
    participant U as User / Platform
    participant RC as run_conversation()
    participant SP as _build_system_prompt()
    participant LLM as LLM API
    participant TE as _execute_tool_calls()
    participant CC as ContextCompressor

    U->>RC: user_message + conversation_history
    RC->>RC: 输入清洗 + 状态重置
    
    alt 首轮会话
        RC->>SP: 构建 System Prompt (七层组装)
        SP-->>RC: cached_system_prompt
    else 继续会话
        RC->>RC: 从 Session DB 加载已缓存的 prompt
    end

    RC->>CC: 预飞压缩检查 (历史是否超限?)
    CC-->>RC: 压缩后的 messages (如需要)

    loop api_call_count < 90 && budget.remaining > 0
        RC->>RC: 中断检查 + 预算消耗
        RC->>LLM: messages + system_prompt + tools schema
        LLM-->>RC: assistant response
        
        alt 纯文本响应 (无 tool_calls)
            RC-->>U: final_response
        else 包含 tool_calls
            RC->>TE: 调度工具执行
            
            alt 可并行 (只读/路径不重叠)
                TE->>TE: ThreadPoolExecutor (max 8 workers)
            else 需串行
                TE->>TE: 逐个执行
            end
            
            TE-->>RC: tool results 追加到 messages
            RC->>CC: token 阈值检查
            
            opt 超过阈值
                CC->>CC: 修剪旧工具输出 + LLM 摘要中间轮次
                CC-->>RC: 压缩后的 messages
            end
        end
    end
```

---

## 小结

`AIAgent` 是 Hermes 的运行时心脏。它的核心设计可以用三个关键词概括：

- **缓存优先** -- System Prompt 构建一次、跨轮复用，最大化 prefix cache 命中
- **保守并行** -- 只在证明安全时才并行执行工具，宁可慢不可错
- **渐进压缩** -- 上下文窗口的管理不是一次性截断，而是多轮迭代的有损摘要，保护头尾、压缩中间

后续章节将深入每个子系统：Chapter 1 解剖 System Prompt 的完整组装逻辑，Chapter 2 展开工具注册与执行框架，Chapter 3 分析上下文压缩的算法细节。

---

| 上一节 | 目录 | 下一节 |
|--------|------|--------|
| [0.2 启动流程概览](./02-bootstrap-overview.md) | [Chapter 0 目录](./README.md) | [0.4 工具与技能概览](./04-tools-skills-overview.md) |
