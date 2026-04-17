# 8.2 轨迹管道

> **定位**: 本节解析 Hermes Agent 的轨迹数据管道 -- 从 `BatchRunner` 的大规模并行轨迹采集，到 `TrajectoryCompressor` 的智能压缩，再到最终的训练数据格式。读完之后你会理解如何将 Agent 的多轮对话记录转化为可供模型训练的高质量数据。

## 涉及的文件

| 文件 / 目录 | 角色 | 行数 |
|---|---|---|
| `batch_runner.py` | 批量轨迹生成 -- 多进程并行、检查点恢复、统计聚合 | 1,287 |
| `trajectory_compressor.py` | 轨迹压缩 -- 保护区间、LLM 摘要、token 预算 | 1,459 |
| `run_agent.py` | Agent 引擎 -- `AIAgent._convert_to_trajectory_format()` 格式化 | 10,829 |
| `toolset_distributions.py` | 工具集分布定义 -- 概率采样策略 | -- |
| `configs/trajectory_compression.yaml` | 压缩配置 -- tokenizer、目标 token 数、保护策略 | -- |

---

## BatchRunner: 大规模轨迹采集

`BatchRunner`（`batch_runner.py:514-1110`）是 Phase 1 数据管道的核心，负责从 JSONL 数据集批量生成 Agent 轨迹。

### 整体流程

```mermaid
flowchart TB
    DS["JSONL Dataset<br/>(prompt 字段)"] --> LOAD["_load_dataset()<br/>加载 + 验证"]
    LOAD --> BATCH["_create_batches()<br/>按 batch_size 分片"]
    BATCH --> POOL["multiprocessing.Pool<br/>(num_workers 进程)"]

    subgraph Worker["每个 Worker 进程"]
        W_SAMPLE["sample_toolsets_from_distribution()"] --> W_AGENT["AIAgent 初始化<br/>(selected_toolsets)"]
        W_AGENT --> W_RUN["run_conversation(prompt, task_id)"]
        W_RUN --> W_EXTRACT["_extract_tool_stats()<br/>_extract_reasoning_stats()"]
        W_EXTRACT --> W_TRAJ["_convert_to_trajectory_format()"]
        W_TRAJ --> W_SAVE["append to batch_N.jsonl"]
    end

    POOL -->|"imap_unordered"| Worker
    Worker --> CKPT["增量 checkpoint<br/>(每 batch 完成后写入)"]
    Worker --> COMBINE["合并所有 batch_*.jsonl<br/>-> trajectories.jsonl"]
    COMBINE --> FILTER["过滤 corrupted entries<br/>(无效工具名检查)"]
    FILTER --> FINAL["最终 trajectories.jsonl"]
```

### 关键设计点

**1. 容错与恢复**

`BatchRunner` 的恢复机制经历了从索引匹配到内容匹配的演进。`_scan_completed_prompts_by_content()`（`batch_runner.py:714-756`）扫描已有 batch 文件，提取每条轨迹中第一条 human 消息的文本，构建已完成 prompt 的集合：

```python
# file: batch_runner.py:714-756
def _scan_completed_prompts_by_content(self) -> set:
    completed_prompts = set()
    batch_files = sorted(self.output_dir.glob("batch_*.jsonl"))
    for batch_file in batch_files:
        with open(batch_file, 'r', encoding='utf-8') as f:
            for line in f:
                entry = json.loads(line.strip())
                if entry.get("failed", False):
                    continue
                conversations = entry.get("conversations", [])
                for msg in conversations:
                    if msg.get("from") == "human":
                        prompt_text = msg.get("value", "").strip()
                        if prompt_text:
                            completed_prompts.add(prompt_text)
                        break
    return completed_prompts
```

这比简单的索引匹配更健壮 -- 即使数据集顺序变化或索引不一致，也能正确识别已处理的 prompt。

**2. 增量检查点**

每个 batch 完成后立即写入 checkpoint（`batch_runner.py:926-943`），而非等待全部完成。这意味着即使进程在第 50/100 个 batch 处崩溃，重启后只需处理剩余 50 个。

```python
# file: batch_runner.py:926-943
for result in pool.imap_unordered(_process_batch_worker, tasks):
    results.append(result)
    progress.update(task, advance=1)
    # 增量 checkpoint -- 每 batch 完成后立即保存
    checkpoint_data['completed_prompts'] = sorted(completed_prompts_set)
    self._save_checkpoint(checkpoint_data, lock=checkpoint_lock)
```

**3. 每 prompt 工具集采样**

每个 prompt 独立调用 `sample_toolsets_from_distribution(config["distribution"])` 采样工具集（`batch_runner.py:307`）。这使得生成的轨迹覆盖不同工具组合，避免模型过拟合到特定工具集。

**4. 零推理过滤**

没有任何推理内容（无 `<REASONING_SCRATCHPAD>` 也无 native thinking tokens）的轨迹被丢弃（`batch_runner.py:443-447`）。这确保训练数据中模型始终展示了"思考过程"。

**5. 损坏条目过滤**

合并 batch 文件时，检查 `tool_stats` 中的工具名是否在 `ALL_POSSIBLE_TOOLS`（从 `model_tools.TOOL_TO_TOOLSET_MAP` 自动派生）中（`batch_runner.py:1021-1029`）。包含模型幻觉工具名的条目被过滤。

> **设计洞察 -- 数据管道的防御性设计**: BatchRunner 在多个层面进行防御：prompt 级别的内容匹配恢复、batch 级别的增量 checkpoint、条目级别的工具名验证、轨迹级别的推理存在性检查。每一层都假设前一层可能失败，形成了一个具备"纵深防御"特性的数据管道。这在大规模生成（数千条轨迹、多小时运行）中至关重要。

---

## 轨迹数据格式

BatchRunner 生成的 JSONL 条目包含以下结构：

```json
{
  "prompt_index": 42,
  "conversations": [
    {"from": "system", "value": "..."},
    {"from": "human", "value": "..."},
    {"from": "gpt", "value": "...(tool_calls)..."},
    {"from": "tool", "value": "...(tool_result)..."},
    {"from": "gpt", "value": "...(final_answer)..."}
  ],
  "metadata": {"batch_num": 3, "timestamp": "...", "model": "..."},
  "completed": true,
  "partial": false,
  "api_calls": 5,
  "toolsets_used": ["terminal", "file", "web"],
  "tool_stats": {
    "terminal": {"count": 3, "success": 3, "failure": 0},
    "read_file": {"count": 1, "success": 1, "failure": 0}
  },
  "tool_error_counts": {"terminal": 0, "read_file": 0, "...": 0}
}
```

**关键字段说明**:

- `conversations`: ShareGPT 格式（`from`/`value` 对），使用 `system`/`human`/`gpt`/`tool` 角色标记
- `tool_stats` / `tool_error_counts`: 归一化到 `ALL_POSSIBLE_TOOLS` 全集（`batch_runner.py:60-111`），确保 Arrow/Parquet schema 一致性
- `partial`: 如果模型因连续无效 tool call 被强制停止，标记为 `true`
- `completed`: 模型是否自然完成对话

---

## TrajectoryCompressor: 智能轨迹压缩

`TrajectoryCompressor`（`trajectory_compressor.py:304-877`）将超长轨迹压缩到目标 token 预算内，同时保留训练信号质量。

### 压缩策略

核心思想是 **保护首尾、压缩中间**：

```mermaid
graph LR
    subgraph Protected_Head["保护区 (Head)"]
        SYS["system"] --> HUMAN["human (首条)"]
        HUMAN --> GPT1["gpt (首条)"]
        GPT1 --> TOOL1["tool (首条)"]
    end

    subgraph Compressible["可压缩区 (Middle)"]
        GPT2["gpt"] --> TOOL2["tool"]
        TOOL2 --> GPT3["gpt"]
        GPT3 --> TOOL3["tool"]
        TOOL3 --> GPTN["...更多轮次..."]
    end

    subgraph Protected_Tail["保护区 (Tail, 最后 N 轮)"]
        GPTL["gpt (最后)"]
        TOOLL["tool (最后)"]
        FINAL["gpt (结论)"]
    end

    GPTN -->|"LLM 摘要<br/>替换为单条 human 消息"| SUMMARY["[CONTEXT SUMMARY]: ..."]
    SUMMARY --> GPTL
```

### 压缩算法详解

算法在 `compress_trajectory()`（`trajectory_compressor.py:660-778`）中实现：

**Step 1: 计算 token 数**

使用 HuggingFace tokenizer（默认 `moonshotai/Kimi-K2-Thinking`）精确计算每轮 token 数。

**Step 2: 判断是否需要压缩**

如果总 token 数 <= `target_max_tokens`（默认 15,250），直接跳过。

**Step 3: 确定保护区间**

`_find_protected_indices()`（`trajectory_compressor.py:447-493`）标记不可压缩的轮次：
- 首条 system / human / gpt / tool 消息
- 最后 N 轮（`protect_last_n_turns`，默认 4）

**Step 4: 渐进式压缩**

从可压缩区的起点开始，逐轮累积 token 数，直到累积量 >= 需要节省的 token 数 + 摘要目标 token 数（`summary_target_tokens`，默认 750）：

```python
# file: trajectory_compressor.py:718-728
target_tokens_to_compress = tokens_to_save + self.config.summary_target_tokens

accumulated_tokens = 0
compress_until = compress_start

for i in range(compress_start, compress_end):
    accumulated_tokens += turn_tokens[i]
    compress_until = i + 1
    if accumulated_tokens >= target_tokens_to_compress:
        break
```

**Step 5: LLM 摘要生成**

被压缩的轮次内容发送给摘要模型（默认 `google/gemini-3-flash-preview`），生成以 `[CONTEXT SUMMARY]:` 为前缀的摘要，替换整个压缩区间为一条 `human` 消息。

**Step 6: 注入通知**

如果 `add_summary_notice` 启用，在 system 消息末尾追加提示（`trajectory_compressor.py:755-757`），告知模型部分历史已被摘要。

### 异步并行压缩

目录级处理使用 `asyncio.Semaphore` 限制并发 API 调用数（`max_concurrent_requests`，默认 50），通过 `asyncio.gather()` 并行处理所有轨迹（`trajectory_compressor.py:1088-1094`）。每条轨迹有独立的超时控制（`per_trajectory_timeout`，默认 300 秒）。

### 指标体系

`TrajectoryMetrics` 和 `AggregateMetrics`（`trajectory_compressor.py:155-301`）提供详细的压缩统计：

| 指标 | 说明 |
|------|------|
| `original_tokens` / `compressed_tokens` | 压缩前后 token 数 |
| `compression_ratio` | 压缩比（compressed / original） |
| `turns_removed` | 被压缩的轮次数 |
| `still_over_limit` | 压缩后是否仍超限 |
| `summarization_api_calls` / `summarization_errors` | 摘要 API 调用次数和错误次数 |

> **设计洞察 -- "按需压缩"而非"全量压缩"**: `TrajectoryCompressor` 的一个关键设计选择是只压缩到刚好满足 token 预算即停（`batch_runner.py:727-728` 的 `break` 条件），而非压缩整个中间区域。这最大限度保留了原始轨迹中的详细工具交互，只在必要时才用摘要替代。保留的中间轮次让模型在训练时能看到真实的工具调用-结果序列，而非全部被摘要化的抽象描述。

---

## 端到端数据流

从原始 prompt 到可训练数据的完整流程：

```mermaid
flowchart TB
    subgraph Collect["1. 采集"]
        PROMPTS["JSONL 提示数据集"] --> BR["BatchRunner<br/>(多进程并行)"]
        BR -->|"每 prompt"| AGENT["AIAgent.run_conversation()"]
        AGENT -->|"多轮 tool calling"| TRAJ["原始轨迹<br/>(from/value 格式)"]
    end

    subgraph Filter["2. 过滤"]
        TRAJ --> R_CHECK{"推理内容<br/>存在？"}
        R_CHECK -->|"无推理"| DISCARD["丢弃"]
        R_CHECK -->|"有推理"| T_CHECK{"工具名<br/>合法？"}
        T_CHECK -->|"非法工具名"| DISCARD
        T_CHECK -->|"合法"| VALID["有效轨迹"]
    end

    subgraph Compress["3. 压缩"]
        VALID --> TOKEN{"超过 target_max_tokens<br/>(15,250)?"}
        TOKEN -->|"否"| PASS["直接通过"]
        TOKEN -->|"是"| COMP["TrajectoryCompressor"]
        COMP -->|"LLM 摘要中间轮次"| COMPRESSED["压缩后轨迹"]
    end

    subgraph Output["4. 输出"]
        PASS --> FINAL_JSONL["trajectories_compressed.jsonl"]
        COMPRESSED --> FINAL_JSONL
        FINAL_JSONL --> HF["上传 HuggingFace<br/>供 Atropos 消费"]
    end
```

### CLI 使用示例

```bash
# 1. 批量生成轨迹
python batch_runner.py \
    --dataset_file=data/prompts.jsonl \
    --batch_size=10 \
    --run_name=training_v1 \
    --distribution=development \
    --model=anthropic/claude-sonnet-4.6 \
    --num_workers=4 \
    --max_turns=10

# 2. 从中断处恢复
python batch_runner.py \
    --dataset_file=data/prompts.jsonl \
    --batch_size=10 \
    --run_name=training_v1 \
    --resume

# 3. 压缩轨迹
python trajectory_compressor.py \
    --input=data/training_v1 \
    --target_max_tokens=15250

# 4. 压缩单个文件的 15% 样本
python trajectory_compressor.py \
    --input=data/training_v1/trajectories.jsonl \
    --sample_percent=15
```

---

## 配置管理

### BatchRunner 配置

通过 CLI 参数传递，关键参数：

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--batch_size` | (必填) | 每 batch 的 prompt 数 |
| `--num_workers` | 4 | 并行 worker 进程数 |
| `--distribution` | `"default"` | 工具集分布名称 |
| `--max_turns` | 10 | 每 prompt 最大 tool calling 轮次 |
| `--max_tokens` | (模型默认) | 模型响应最大 token 数 |
| `--reasoning_effort` | (无) | OpenRouter 推理强度（none/low/medium/high） |
| `--max_samples` | (全部) | 只处理前 N 条 |

### TrajectoryCompressor 配置

通过 YAML 文件（`configs/trajectory_compression.yaml`）或 CLI 覆盖：

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `target_max_tokens` | 15,250 | 目标 token 上限 |
| `summary_target_tokens` | 750 | 摘要目标 token 数 |
| `protect_last_n_turns` | 4 | 保护尾部轮次数 |
| `summarization_model` | `google/gemini-3-flash-preview` | 摘要生成模型 |
| `max_concurrent_requests` | 50 | 最大并发 API 调用 |
| `per_trajectory_timeout` | 300 (秒) | 每条轨迹处理超时 |
| `tokenizer_name` | `moonshotai/Kimi-K2-Thinking` | token 计数用 tokenizer |

---

## 工具统计归一化

为确保生成的 JSONL 数据能被 HuggingFace Datasets 正确加载（Arrow/Parquet schema 要求所有行具有一致的字段集），`_normalize_tool_stats()`（`batch_runner.py:60-87`）将每条轨迹的工具统计补全到 `ALL_POSSIBLE_TOOLS` 全集：

```python
# file: batch_runner.py:50-54
ALL_POSSIBLE_TOOLS = set(TOOL_TO_TOOLSET_MAP.keys())

# file: batch_runner.py:60-87
def _normalize_tool_stats(tool_stats):
    normalized = {}
    for tool in ALL_POSSIBLE_TOOLS:
        if tool in tool_stats:
            normalized[tool] = tool_stats[tool].copy()
        else:
            normalized[tool] = DEFAULT_TOOL_STATS.copy()
    # 也保留意外的新工具
    for tool, stats in tool_stats.items():
        if tool not in normalized:
            normalized[tool] = stats.copy()
    return normalized
```

`ALL_POSSIBLE_TOOLS` 从 `model_tools.TOOL_TO_TOOLSET_MAP` 自动派生，新增工具时无需手动更新。

---

## 导航

| 上一篇 | 下一篇 |
|--------|--------|
| [8.1 RL 环境体系](./81-rl-environments.md) | [Chapter 9: Prompt 工程](../c09-prompt-engineering/README.md) |

| 上一章 | 下一章 |
|--------|--------|
| [Chapter 7: 终端执行环境](../c07-terminal-environments/README.md) | [Chapter 9: Prompt 工程](../c09-prompt-engineering/README.md) |
