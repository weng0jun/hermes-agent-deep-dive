# 8.1 RL 环境体系

> **定位**: 本节解析 Hermes Agent 的 RL 训练环境架构 -- 从抽象基类 `HermesAgentBaseEnv` 的双阶段服务器模式，到 11 个 Tool Call Parser 适配不同模型族，再到 `HermesAgentLoop` 在 RL 语境下的工具执行循环。读完之后你会理解如何用一套统一抽象支撑从 SFT 数据生成到端到端 RL 训练的全流程。

## 涉及的文件

| 文件 / 目录 | 角色 | 行数 |
|---|---|---|
| `environments/hermes_base_env.py` | 抽象基类 -- 双阶段服务器、工具集解析、轨迹收集 | 715 |
| `environments/agent_loop.py` | Agent 循环引擎 -- 多轮工具调用执行 | 535 |
| `environments/tool_call_parsers/__init__.py` | Parser 注册表 -- 装饰器模式注册 11 个 Parser | 121 |
| `environments/tool_call_parsers/hermes_parser.py` | Hermes 格式 Parser -- `<tool_call>` 标签解析 | 76 |
| `environments/tool_context.py` | ToolContext -- 奖励函数的无限制工具访问 | ~120 |
| `environments/terminal_test_env/` | 最小 RL 环境 -- 文件创建验证 | -- |
| `environments/hermes_swe_env/` | SWE 环境 -- 软件工程任务 | -- |
| `environments/web_research_env.py` | Web 研究环境 -- 多源搜索 + LLM Judge | -- |
| `environments/agentic_opd_env.py` | Agentic OPD 环境 | -- |
| `environments/benchmarks/` | 3 个基准测试（tblite, terminalbench_2, yc_bench） | -- |
| `tools/rl_training_tool.py` | 10 个 RL 工具 -- 环境发现、配置、训练生命周期 | 1,376 |

---

## 双阶段服务器架构

`HermesAgentBaseEnv` 的核心设计是区分两种运行模式，对应模型训练的不同阶段：

### Phase 1: OpenAI Server 模式

用于 SFT 数据生成（Supervised Fine-Tuning）和评估。服务器（VLLM、SGLang、OpenRouter、OpenAI API）通过 `/v1/chat/completions` 端点原生处理工具调用解析。客户端获得结构化的 `tool_calls` 对象，无需额外解析。

关键判定逻辑在 `_use_managed_server()` 方法中：

```python
# file: environments/hermes_base_env.py:328-345
def _use_managed_server(self) -> bool:
    if not self.server.servers:
        return False
    server = self.server.servers[0]
    from atroposlib.envs.server_handling.openai_server import OpenAIServer
    return not isinstance(server, OpenAIServer)
```

如果服务器是 `OpenAIServer` 实例，则使用 Phase 1 模式；否则进入 Phase 2。

### Phase 2: ManagedServer 模式

用于真正的 RL 训练。通过 VLLM/SGLang 的 `/generate` 端点获取精确的 token ID 和 logprobs，这是 PPO/GRPO 等 RL 算法的必要数据。由于 `/generate` 返回原始文本而非结构化工具调用，需要客户端 Tool Call Parser 重建 `tool_calls` 对象。

```mermaid
flowchart LR
    subgraph Phase1["Phase 1: SFT / Eval"]
        S1["OpenAI Server"] -->|"/v1/chat/completions"| R1["结构化 tool_calls"]
        R1 --> LOOP1["Agent Loop"]
    end

    subgraph Phase2["Phase 2: RL Training"]
        S2["VLLM / SGLang"] -->|"/generate"| RAW["原始文本 + logprobs"]
        RAW --> PARSER["Tool Call Parser<br/>(11 种)"]
        PARSER --> R2["重建 tool_calls"]
        R2 --> LOOP2["Agent Loop"]
        LOOP2 -->|"tokens + masks"| TRAINER["Tinker Trainer<br/>(PPO/GRPO)"]
    end
```

> **设计洞察 -- 双阶段的渐进策略**: Phase 1 和 Phase 2 不是互斥的，而是渐进的。团队可以先用 Phase 1 + OpenRouter 快速验证环境逻辑（prompt 构造、reward 函数、tool 执行），再切换到 Phase 2 + 本地 VLLM 进行真正的梯度更新。`HermesAgentBaseEnv` 的 `collect_trajectory()` 方法（`hermes_base_env.py:489-644`）在两种模式下共享完全相同的 Agent Loop 代码，区别仅在于 server 对象的类型和最终 token 数据的来源。

---

## Tool Call Parser 注册表

11 个 Parser 适配不同模型族的工具调用文本格式。每个 Parser 是 `ToolCallParser` 抽象基类的子类，通过 `@register_parser` 装饰器自注册到全局 `PARSER_REGISTRY`：

```python
# file: environments/tool_call_parsers/__init__.py:61-79
PARSER_REGISTRY: Dict[str, Type[ToolCallParser]] = {}

def register_parser(name: str):
    def decorator(cls: Type[ToolCallParser]) -> Type[ToolCallParser]:
        PARSER_REGISTRY[name] = cls
        return cls
    return decorator
```

### 11 个 Parser 全景

| Parser | 注册名 | 模型族 | 格式特征 |
|--------|--------|--------|---------|
| `HermesToolCallParser` | `hermes` | Hermes / NousHermes | `<tool_call>{"name":..., "arguments":...}</tool_call>` |
| `MistralToolCallParser` | `mistral` | Mistral | `[TOOL_CALLS]` 标记 |
| `LlamaToolCallParser` | `llama3_json` | Llama 3 | JSON 内嵌 `<\|python_tag\|>` |
| `QwenToolCallParser` | `qwen` | Qwen 2.5 | `<tool_call>` + 特定 JSON schema |
| `Qwen3CoderToolCallParser` | `qwen3_coder` | Qwen 3 Coder | Qwen 3 专用格式 |
| `DeepSeekV3ToolCallParser` | `deepseek_v3` | DeepSeek V3 | 特定标记格式 |
| `DeepSeekV31ToolCallParser` | `deepseek_v3_1` | DeepSeek V3.1 | V3.1 迭代格式 |
| `KimiK2ToolCallParser` | `kimi_k2` | Kimi K2 (Moonshot) | Kimi 专用格式 |
| `Glm45ToolCallParser` | `glm45` | GLM-4.5 (Zhipu) | GLM 4.5 格式 |
| `Glm47ToolCallParser` | `glm47` | GLM-4.7 (Zhipu) | GLM 4.7 格式 |
| `LongcatToolCallParser` | `longcat` | Longcat | Longcat 专用格式 |

以 Hermes Parser 为例，其核心逻辑是正则匹配 `<tool_call>` 标签并提取内部 JSON：

```python
# file: environments/tool_call_parsers/hermes_parser.py:31-33
PATTERN = re.compile(
    r"<tool_call>\s*(.*?)\s*</tool_call>|<tool_call>\s*(.*)", re.DOTALL
)
```

注意第二个分支 `<tool_call>\s*(.*)` 处理了截断生成（truncated generation）的情况 -- 模型输出在 `</tool_call>` 闭合标签之前被 max_tokens 截断。

> **设计洞察 -- 无 VLLM 依赖的独立 Parser**: 这 11 个 Parser 是对应 VLLM Parser 的独立重实现（`__init__.py:9-10` 注释明确指出），仅使用标准库（`re`, `json`, `uuid`）和 `openai` 类型。这意味着即使没有安装 VLLM（例如在 SFT 数据生成流程中），Agent Loop 也能通过 fallback 路径解析工具调用。这一设计在 `agent_loop.py:268-289` 中体现 -- 当 `assistant_msg.tool_calls` 为空但内容包含 `<tool_call>` 标签时，自动调用 Hermes Parser 提取。

---

## HermesAgentLoop: RL 语境下的工具执行

`HermesAgentLoop`（`agent_loop.py`）是 RL 环境中的核心执行引擎。与产品 Agent 的 `AIAgent.run_conversation()` 功能对等，但专为 Atropos 集成优化：

### 执行流程

```mermaid
sequenceDiagram
    participant ENV as HermesAgentBaseEnv
    participant LOOP as HermesAgentLoop
    participant SERVER as Server (Phase 1/2)
    participant TOOLS as handle_function_call()
    participant POOL as ThreadPoolExecutor

    ENV->>LOOP: run(messages)
    loop 每轮 (max_turns=30)
        LOOP->>SERVER: chat_completion(messages, tools=...)
        SERVER-->>LOOP: response (tool_calls 或纯文本)
        alt 有 tool_calls
            loop 每个 tool_call
                LOOP->>POOL: run_in_executor(handle_function_call)
                POOL->>TOOLS: handle_function_call(name, args, task_id)
                TOOLS-->>POOL: tool_result (JSON string)
                POOL-->>LOOP: tool_result
                LOOP->>LOOP: maybe_persist_tool_result()
            end
        else 无 tool_calls (模型完成)
            LOOP-->>ENV: AgentResult(finished_naturally=True)
        end
    end
    LOOP-->>ENV: AgentResult(finished_naturally=False, turns_used=max)
```

### 关键设计点

**1. 线程池隔离工具执行**

工具调用通过 `ThreadPoolExecutor` 在独立线程中执行，避免与 Atropos 的异步事件循环冲突：

```python
# file: environments/agent_loop.py:406-416
loop = asyncio.get_event_loop()
_tn, _ta, _tid = tool_name, args, self.task_id
tool_result = await loop.run_in_executor(
    _tool_executor,
    lambda: handle_function_call(
        _tn, _ta, task_id=_tid,
        user_task=_user_task,
    ),
)
```

线程池大小通过 `config.tool_pool_size`（默认 128）配置，在 `HermesAgentBaseEnv.__init__()` 中调用 `resize_tool_pool()` 调整（`hermes_base_env.py:270-271`）。

**2. task_id 实现沙箱隔离**

每个 rollout 获得一个唯一的 `task_id = str(uuid.uuid4())`（`hermes_base_env.py:498`），传递给所有工具调用。这确保同一 group 中并行运行的多个 rollout 各自使用独立的终端沙箱和浏览器会话。

**3. 工具结果预算控制**

`maybe_persist_tool_result()` 和 `enforce_turn_budget()` 在 RL 环境中同样生效（`agent_loop.py:458-480`），防止过长的工具输出耗尽上下文窗口。预算参数通过 `HermesAgentEnvConfig.build_budget_config()` 从环境配置中统一管理。

**4. AgentResult 数据结构**

```python
# file: environments/agent_loop.py:64-78
@dataclass
class AgentResult:
    messages: List[Dict[str, Any]]          # 完整对话历史 (OpenAI 格式)
    managed_state: Optional[Dict[str, Any]] # Phase 2: tokens/logprobs/masks
    turns_used: int = 0                     # LLM 调用次数
    finished_naturally: bool = False        # 模型自然停止 vs 达到 max_turns
    reasoning_per_turn: List[Optional[str]] # 每轮的推理内容
    tool_errors: List[ToolError]            # 工具执行错误记录
```

---

## ToolContext: 奖励函数的全权工具访问

`ToolContext`（`tool_context.py`）是奖励函数（`compute_reward()`）中最关键的参数。它给予验证逻辑对 Hermes Agent 全部工具的无限制访问权，且复用 rollout 期间的同一沙箱（同一 `task_id`）。

典型用法：

```python
# file: environments/tool_context.py:12-23 (docstring 示例)
async def compute_reward(self, item, result, ctx):
    # 在模型的终端沙箱中运行测试
    test = ctx.terminal("pytest -v")
    if test["exit_code"] == 0:
        return 1.0

    # 检查文件是否被创建
    content = ctx.read_file("/workspace/solution.py")
    if content.get("content"):
        return 0.5

    return 0.0
```

这意味着 reward 函数不必通过硬编码的检查逻辑来验证模型行为 -- 它可以调用终端运行测试套件、用浏览器检查网页状态、读取文件比对内容，甚至调用视觉工具检查 UI 截图。

---

## 具体 RL 环境

### TerminalTestEnv -- 最小验证环境

`environments/terminal_test_env/terminal_test_env.py` 是最简单的 RL 环境，不依赖外部数据集，使用内联任务定义。3 个训练任务 + 1 个评估任务，每个任务要求模型在终端创建特定内容的文件，reward 函数读取文件验证内容是否匹配。

### WebResearchEnv -- 多源 Web 研究

`environments/web_research_env.py` 训练模型进行多步骤 Web 研究。使用 Google FRAMES 基准数据集，reward 信号包含四个维度：答案正确性（LLM Judge）、来源多样性（>=2 个不同域名）、效率（惩罚过多 tool calls）、工具使用（奖励使用 web 工具）。

### HermesSWEEnv -- 软件工程任务

`environments/hermes_swe_env/` 面向 SWE-bench 风格的软件工程任务，模型需要在沙箱中修复代码、通过测试。

### 基准测试

`environments/benchmarks/` 包含 3 个基准测试目录：

| 基准 | 用途 |
|------|------|
| `tblite` | 轻量级测试基准 |
| `terminalbench_2` | 终端操作基准（89 个任务） |
| `yc_bench` | YC 基准 |

---

## 10 个 RL 工具

`tools/rl_training_tool.py` 向 Agent 暴露 10 个 RL 相关工具，使 Hermes Agent 本身能够管理 RL 训练流程：

| 工具 | 功能 |
|------|------|
| `rl_list_environments` | 扫描 Atropos 环境目录，AST 发现 BaseEnv 子类 |
| `rl_select_environment` | 选择环境并加载其 Pydantic 配置 |
| `rl_get_current_config` | 返回可配置字段（区分 locked / configurable） |
| `rl_edit_config` | 修改配置字段（locked 字段拒绝修改） |
| `rl_start_training` | 启动三进程训练（run-api + trainer + env） |
| `rl_check_status` | 查询训练状态（30 分钟速率限制） |
| `rl_stop_training` | 停止训练进程 |
| `rl_get_results` | 获取训练结果和 WandB 指标 |
| `rl_list_runs` | 列出所有训练任务 |
| `rl_test_inference` | 快速推理测试（3 模型 x 3 步 x 16 completions） |

训练启动流程 spawn 三个子进程（`rl_training_tool.py:314-428`）：

```
1. run-api          -- Atropos 轨迹 API 服务器
2. launch_training  -- Tinker Trainer + 推理服务器 (端口 8001)
3. environment.py   -- 选定的 Atropos 环境
```

> **设计洞察 -- 自举式训练管理**: Hermes Agent 通过 10 个 RL 工具管理自己的训练流程，这是一种"元 Agent"模式。Agent 可以扫描可用环境、调整超参数、启动训练、监控指标、在表现不佳时停止训练并调整配置重试。`LOCKED_FIELDS`（`rl_training_tool.py:72-106`）锁定了基础设施参数（tokenizer、端口、学习率），防止 Agent 修改可能导致训练崩溃的底层配置。

---

## 工具集解析与分布式采样

`HermesAgentBaseEnv._resolve_tools_for_group()`（`hermes_base_env.py:289-322`）支持两种工具集配置模式：

1. **显式列表**: `enabled_toolsets = ["terminal", "file", "web"]` -- 固定工具集
2. **概率分布**: `distribution = "development"` -- 从预定义分布中采样工具集

分布式采样使得每个 training group 获得不同的工具组合，增加训练数据的多样性。工具集在 `collect_trajectories()` 中解析一次，然后由该 group 内所有并行 rollout 共享。

---

## 导航

| 上一篇 | 下一篇 |
|--------|--------|
| [Chapter 8 README](./README.md) | [8.2 轨迹管道](./82-trajectory-pipeline.md) |

| 上一章 | 下一章 |
|--------|--------|
| [Chapter 7: 终端执行环境](../c07-terminal-environments/README.md) | [Chapter 9: Prompt 工程](../c09-prompt-engineering/README.md) |
