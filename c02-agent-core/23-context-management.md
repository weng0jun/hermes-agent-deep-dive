# 2.3 上下文管理 -- Compressing Without Forgetting

> 当一个复杂的编程任务需要 40 轮工具调用，每轮 `read_file` 返回 2000 行代码时，对话历史会迅速膨胀到几十万 token。`ContextCompressor` 的任务是在不丢失关键信息的前提下，将对话压缩到 context window 的安全范围内。本节拆解它的五阶段算法、head/tail 保护策略、以及结构化摘要模板的设计意图。

## 涉及的文件

| 文件 | 关键区域 | 职责 |
|------|---------|------|
| `agent/context_compressor.py:60-170` | `ContextCompressor.__init__` | 初始化阈值、尾部 token 预算、摘要上限 |
| `agent/context_compressor.py:186-241` | `_prune_old_tool_results` | Phase 1: 裁剪旧工具输出（无 LLM 调用） |
| `agent/context_compressor.py:247-316` | `_serialize_for_summary` / `_compute_summary_budget` | 摘要输入序列化 + 动态预算 |
| `agent/context_compressor.py:318-483` | `_generate_summary` | Phase 3: 结构化 LLM 摘要（首次 / 迭代更新） |
| `agent/context_compressor.py:604-660` | `_find_tail_cut_by_tokens` | 尾部保护：token 预算驱动的切分点 |
| `agent/context_compressor.py:666-820` | `compress` | 主入口：五阶段算法的编排 |
| `agent/context_compressor.py:499-598` | `_sanitize_tool_pairs` / `_align_boundary_*` | 压缩后的完整性修复 |
| `agent/context_engine.py:32-185` | `ContextEngine` 基类 | 可插拔架构：定义 compress/should_compress 接口 |

---

## 1. 可插拔架构

`ContextCompressor` 不是唯一的选择。它继承自 `ContextEngine` 抽象基类：

```python
# file: context_engine.py:32-90 (关键接口)
class ContextEngine(ABC):
    @abstractmethod
    def should_compress(self, prompt_tokens: int = None) -> bool: ...

    @abstractmethod
    def compress(self, messages: List[Dict], current_tokens: int = None) -> List[Dict]: ...

    def get_tool_schemas(self) -> List[Dict]:
        """引擎可以向 Agent 注入自定义工具 (如 LCM 的 lcm_grep)"""
        return []
```

配置文件 `config.yaml` 的 `context.engine` 字段选择引擎。默认是 `"compressor"`。第三方插件可以放在 `plugins/context_engine/<name>/` 目录下替换它。这意味着如果将来有更好的上下文管理策略（比如基于 DAG 的结构化记忆），可以在不修改 `run_agent.py` 的情况下接入。

---

## 2. 阈值计算

压缩不是在 context window 满了之后才触发 -- 那就太晚了。`ContextCompressor` 在初始化时计算一个**压缩阈值**：

```python
# file: context_compressor.py:98-141 (简化)
self.threshold_percent = 0.50  # 默认: context window 的 50%
self.context_length = get_model_context_length(model, ...)

# 阈值 = max(context_length * 50%, 64K)
# 64K 下限防止大 context 模型 (1M) 在 50% 时过早压缩
self.threshold_tokens = max(
    int(self.context_length * threshold_percent),
    MINIMUM_CONTEXT_LENGTH,  # 64_000
)

# 尾部保护预算 = 阈值 * 摘要比例
self.tail_token_budget = int(self.threshold_tokens * self.summary_target_ratio)

# 摘要 token 上限 = min(context_length * 5%, 12_000)
self.max_summary_tokens = min(
    int(self.context_length * 0.05),
    _SUMMARY_TOKENS_CEILING,  # 12_000
)
```

以一个 200K context 的 Claude Sonnet 4 为例：
- `threshold_tokens = max(200000 * 0.50, 64000) = 100,000`
- `tail_token_budget = 100000 * 0.20 = 20,000`
- `max_summary_tokens = min(200000 * 0.05, 12000) = 10,000`

---

## 3. 五阶段压缩算法

```mermaid
flowchart TD
    A["compress(messages, current_tokens)"] --> B["Phase 1: 裁剪旧工具输出\n(无 LLM 调用)"]
    B --> C["Phase 2: 确定边界\nhead: 前 3 条消息\ntail: ~20K tokens 的最近消息"]
    C --> D["Phase 3: LLM 结构化摘要\n(辅助模型, 非主模型)"]
    D --> E["Phase 4: 组装压缩消息列表\nhead + summary + tail"]
    E --> F["Phase 5: 修复 tool_call/tool_result 孤儿对"]
```

### Phase 1: 裁剪旧工具输出

这是一个**零成本预处理** -- 不调用任何 LLM：

```python
# file: context_compressor.py:186-241 (简化)
def _prune_old_tool_results(self, messages, protect_tail_count, protect_tail_tokens):
    for i in range(prune_boundary):
        msg = result[i]
        if msg.get("role") != "tool":
            continue
        if len(msg.get("content", "")) > 200:
            result[i] = {**msg, "content": "[Old tool output cleared to save context space]"}
            pruned += 1
    return result, pruned
```

只裁剪超过 200 字符的旧工具输出。200 字符以下的结果（如简短的成功/失败消息）保留不动。尾部保护区内的工具输出不被触碰。

### Phase 2: 确定保护边界

head 保护固定为前 3 条消息（system prompt + 第一轮对话）。tail 保护使用 **token 预算驱动**：

```python
# file: context_compressor.py:604-660 (简化)
def _find_tail_cut_by_tokens(self, messages, head_end, token_budget=None):
    """从末尾向前累加 token，直到预算用完。"""
    token_budget = token_budget or self.tail_token_budget  # ~20K tokens
    soft_ceiling = int(token_budget * 1.5)  # 允许 1.5x 弹性
    min_tail = 3  # 硬底线: 至少保留 3 条

    for i in range(n - 1, head_end - 1, -1):
        msg_tokens = len(content) // 4 + 10  # 粗估: ~4 字符/token
        if accumulated + msg_tokens > soft_ceiling and (n - i) >= min_tail:
            break
        accumulated += msg_tokens
        cut_idx = i

    # 对齐到 tool_call/result 组边界 -- 不在组内部切割
    cut_idx = self._align_boundary_backward(messages, cut_idx)
    return max(cut_idx, head_end + 1)
```

1.5x soft ceiling 的意义：如果刚好卡在一条很大的消息（比如一个 5000 token 的 `read_file` 结果）上，允许超过预算以避免把这条消息切到中间。

> **设计洞察 -- Token 预算 vs 固定消息数**: 早期版本使用固定的 `protect_last_n = 20` 条消息作为尾部保护。但在工具密集的对话中，20 条消息可能只覆盖 5 分钟的工作（每轮工具调用产生 assistant + tool 两条消息），而在纯对话中 20 条可能覆盖整个下午。Token 预算让保护区的"信息量"而非"消息数"保持一致。

### Phase 3: 结构化 LLM 摘要

摘要使用辅助模型（便宜/快速的模型，通过 `auxiliary_client.call_llm` 路由），不消耗主模型的 token。摘要提示使用一个精心设计的模板：

```python
# file: context_compressor.py:348-404 (关键模板结构)
_summarizer_preamble = (
    "You are a summarization agent creating a context checkpoint. "
    "Your output will be injected as reference material for a DIFFERENT "
    "assistant that continues the conversation. "
    "Do NOT respond to any questions or requests in the conversation -- "
    "only output the structured summary."
)

_template_sections = """## Goal
[What the user is trying to accomplish]

## Constraints & Preferences
[User preferences, coding style, constraints]

## Progress
### Done / ### In Progress / ### Blocked

## Key Decisions
## Resolved Questions
## Pending User Asks
## Relevant Files
## Remaining Work
## Critical Context
## Tools & Patterns"""
```

三个关键设计选择：

1. **"a DIFFERENT assistant" 分离框架** -- 源自 Codex 的启发。告诉摘要模型它的输出会被一个"不同的助手"使用，防止摘要模型自己去回答对话中的问题。
2. **"Resolved Questions" vs "Pending User Asks"** -- 源自 Claude Code 的启发。显式追踪哪些问题已回答、哪些未回答，防止压缩后的模型重复回答已解决的问题。
3. **"Remaining Work" 而非 "Next Steps"** -- "Next Steps" 会被模型解读为主动指令去执行，"Remaining Work" 则被理解为纯粹的上下文信息。

### 迭代更新

首次压缩生成全新摘要。后续压缩使用**迭代更新**策略：

```python
# file: context_compressor.py:406-420 (简化)
if self._previous_summary:
    prompt = f"""
    You are updating a context compaction summary.

    PREVIOUS SUMMARY:
    {self._previous_summary}

    NEW TURNS TO INCORPORATE:
    {content_to_summarize}

    PRESERVE all existing information. ADD new progress.
    Move items from "In Progress" to "Done" when completed.
    Move answered questions to "Resolved Questions".
    """
```

迭代更新比从头摘要更准确：第一次摘要丢失的细节在后续轮次中无法恢复，但迭代更新让已有的信息得以积累。

### 摘要预算动态缩放

摘要的 token 预算不是固定的，而是根据被压缩内容的量动态调整：

```python
# file: context_compressor.py:247-256
def _compute_summary_budget(self, turns_to_summarize):
    content_tokens = estimate_messages_tokens_rough(turns_to_summarize)
    budget = int(content_tokens * _SUMMARY_RATIO)  # 被压缩内容的 20%
    return max(_MIN_SUMMARY_TOKENS, min(budget, self.max_summary_tokens))
    #          2000                       12000
```

压缩 10 条短消息（~2K tokens）得到 2000 token 的摘要预算；压缩 200 条工具调用（~60K tokens）得到 10000 token 的摘要预算。

### Phase 4: 组装

压缩后的消息列表结构：

```
[0] system prompt (+ 压缩提示注释)
[1] 第一轮用户消息
[2] 第一轮助手回复
[3] --- SUMMARY MESSAGE ---    <-- role 自动选择，避免连续同 role
[4...N] 尾部保护区的最近消息
```

summary 消息的 role 选择需要避免与 head 的最后一条和 tail 的第一条产生连续 same-role 冲突。如果两种 role 都会冲突，summary 会被 **合并到 tail 的第一条消息** 中而非作为独立消息插入：

```python
# file: context_compressor.py:774-801 (简化)
if summary_role == first_tail_role:
    flipped = "assistant" if summary_role == "user" else "user"
    if flipped != last_head_role:
        summary_role = flipped
    else:
        # 两种 role 都冲突 -- 合并到 tail 第一条
        _merge_summary_into_tail = True
```

### Phase 5: 完整性修复

压缩可能产生"孤儿" -- assistant 消息中的 `tool_call` 指向了一个已被压缩掉的 `tool` 结果，或者 `tool` 结果指向了一个已消失的 `tool_call`。API 会拒绝这种不成对的消息：

```python
# file: context_compressor.py:506-564 (简化)
def _sanitize_tool_pairs(self, messages):
    # 1. 移除孤儿 tool 结果 (call_id 没有匹配的 assistant tool_call)
    orphaned_results = result_call_ids - surviving_call_ids
    messages = [m for m in messages
                if not (m["role"] == "tool" and m["tool_call_id"] in orphaned_results)]

    # 2. 为孤儿 tool_call 插入桩结果
    missing_results = surviving_call_ids - result_call_ids
    for tc in msg.get("tool_calls", []):
        if tc_id in missing_results:
            patched.append({
                "role": "tool",
                "content": "[Result from earlier conversation -- see context summary above]",
                "tool_call_id": tc_id,
            })
```

> **设计洞察 -- 边界对齐防止静默数据丢失**: `_align_boundary_backward` 确保压缩边界不会落在 tool_call/result 组的中间。如果不对齐，一个 assistant 消息（包含 3 个 tool_call）可能被保留在尾部，而它的 3 个 tool result 被压缩掉。`_sanitize_tool_pairs` 会为这些 tool_call 插入桩结果，但桩结果只说"see summary above" -- 实际的工具输出信息就丢失了。边界对齐在源头避免了这个问题。

---

## 4. 手动压缩：/compact 命令

用户可以通过 `/compress [focus]` 命令手动触发压缩，并可选地指定聚焦主题：

```python
# file: context_compressor.py:436-440
if focus_topic:
    prompt += f"""
FOCUS TOPIC: "{focus_topic}"
Prioritise preserving all information related to "{focus_topic}".
For content NOT related to the focus topic, summarise more aggressively.
The focus topic sections should receive roughly 60-70% of the summary token budget.
"""
```

这让用户在进行多任务对话时可以说"我现在只关心 authentication 相关的内容"，摘要会给认证相关的文件路径、命令、错误信息保留完整细节，而把不相关的部分压缩为一句话。

---

## 5. 摘要失败的降级策略

如果辅助模型不可用（网络问题、没有配置辅助 Provider），摘要生成会失败。此时系统不会注入一个空的或无用的摘要 -- 而是注入一个**静态兜底标记**：

```python
# file: context_compressor.py:756-766
if not summary:
    n_dropped = compress_end - compress_start
    summary = (
        f"{SUMMARY_PREFIX}\n"
        f"Summary generation was unavailable. {n_dropped} conversation turns were "
        f"removed to free context space but could not be summarized. ..."
    )
```

同时，摘要失败会触发一个 600 秒的冷却期（`_SUMMARY_FAILURE_COOLDOWN_SECONDS`），在此期间不再尝试生成摘要，直接使用静态标记。这防止了在辅助模型持续不可用时重复发起注定失败的 LLM 调用。

---

## 6. 与主循环的集成

`run_conversation` 在三个时点调用压缩：

| 时点 | 触发条件 | 来源 |
|------|---------|------|
| 预飞检查 | 进入主循环前，估算 token > threshold | `run_agent.py:7906-7955` |
| API 响应后 | `compressor.should_compress(prompt_tokens)` 返回 True | 主循环内部 |
| API 错误恢复 | `error_classifier` 返回 `should_compress=True` | `run_agent.py:9150-9378` |

第三个时点尤其重要：当 API 返回 context_overflow 或 payload_too_large 错误时，系统先压缩再重试，而不是直接报错。最多尝试 `max_compression_attempts = 3` 次压缩。

---

## 小结

| 设计决策 | 选择 | 理由 |
|---------|------|------|
| 触发时机 | context_length * 50% 阈值 | 留足安全余量，不等到满了才压缩 |
| 尾部保护 | Token 预算 (~20K) | 比固定消息数更一致的"信息量"保护 |
| 摘要策略 | 结构化模板 + 迭代更新 | 追踪进度、决策、待办，而非只是"发生了什么" |
| 摘要模型 | 辅助模型 (便宜/快速) | 不消耗主模型 token，降低成本 |
| 失败降级 | 静态标记 + 600s 冷却 | 有总比没有好，但不重复无效尝试 |
| 完整性 | 工具对修复 + 边界对齐 | 防止 API 拒绝不成对的 tool_call/result |

---

> 下一节: [2.4 流式响应与重试](./24-streaming-retry.md)
> 上一节: [2.2 多模型抽象层](./22-model-abstraction.md)
> 返回: [Chapter 2 README](./README.md)
