# Chapter 8: 强化学习与训练管道 -- RL & Training Pipeline

> Hermes Agent 不仅是一个产品级 Agent，也是训练下一代工具调用模型的数据引擎。本章深入 RL 环境体系、轨迹生成管道和训练闭环：从 `HermesAgentBaseEnv` 的双阶段服务器抽象，到 `batch_runner` 的大规模轨迹采集，再到 `trajectory_compressor` 的智能压缩。

## 本章结构

| 节 | 主题 | 核心问题 |
|---|------|---------|
| [8.1 RL 环境体系](./81-rl-environments.md) | HermesAgentBaseEnv、Tool Call Parser、基准测试、Agent 循环 | 如何用一个抽象基类统一所有 RL 环境，同时兼容 11 种模型的工具调用格式？ |
| [8.2 轨迹管道](./82-trajectory-pipeline.md) | BatchRunner 批量生成、TrajectoryCompressor 压缩、训练数据格式 | 如何从原始提示词到可训练数据，经历采集、过滤、压缩的完整管道？ |

## 关键数字

- **11 个** Tool Call Parser（Hermes, DeepSeek v3/v3.1, Qwen, Qwen3-Coder, Llama, Mistral, Kimi-K2, GLM-4.5/4.7, Longcat）
- **10 个** RL 工具（`tools/rl_training_tool.py` 注册到 ToolRegistry）
- **3 个** 基准测试环境（tblite, terminalbench_2, yc_bench）
- **4 个** RL 训练环境（terminal_test_env, hermes_swe_env, web_research_env, agentic_opd_env）
- **1,287 行** `batch_runner.py` -- 批量轨迹生成器
- **1,459 行** `trajectory_compressor.py` -- 轨迹压缩器
- **1,376 行** `tools/rl_training_tool.py` -- RL 工具集

## 与邻章的关系

- **Chapter 7 (Terminal Environments)** 覆盖了终端执行后端（local / Docker / SSH / Modal），本章的 RL 环境依赖这些后端为每个 rollout 提供隔离沙箱。
- **Chapter 3 (Tool System)** 覆盖了 ToolRegistry 和工具分发，本章的 Agent 循环通过 `handle_function_call()` 复用同一套工具执行基础设施。
- **Chapter 9 (Prompt Engineering)** 将覆盖 Prompt 构建策略，与本章的 `format_prompt()` / `system_prompt` 设计互补。

## 核心架构图

```mermaid
graph TB
    subgraph DataPipeline["数据管道 (Phase 1: SFT Data Gen)"]
        BR["batch_runner.py<br/>1,287 行"] -->|"JSONL 轨迹"| TC["trajectory_compressor.py<br/>1,459 行"]
        TC -->|"压缩后轨迹"| HF["HuggingFace Dataset<br/>训练数据"]
    end

    subgraph RLTraining["RL 训练 (Phase 2: Atropos + Tinker)"]
        BASE["HermesAgentBaseEnv<br/>(hermes_base_env.py)"] -->|"继承"| ENV1["terminal_test_env"]
        BASE -->|"继承"| ENV2["hermes_swe_env"]
        BASE -->|"继承"| ENV3["web_research_env"]
        BASE -->|"继承"| ENV4["agentic_opd_env"]
        BASE -->|"使用"| LOOP["HermesAgentLoop<br/>(agent_loop.py)"]
        LOOP -->|"dispatch"| TOOLS["handle_function_call()<br/>(model_tools.py)"]
        LOOP -->|"Phase 2 解析"| PARSER["Tool Call Parsers<br/>11 个 Parser"]
    end

    subgraph Orchestration["训练编排"]
        RL_TOOL["rl_training_tool.py<br/>10 个 RL 工具"] -->|"spawn"| API["run-api<br/>(Atropos API)"]
        RL_TOOL -->|"spawn"| TRAINER["launch_training.py<br/>(Tinker Trainer)"]
        RL_TOOL -->|"spawn"| BASE
    end

    subgraph Benchmarks["基准测试"]
        BM1["tblite"]
        BM2["terminalbench_2"]
        BM3["yc_bench"]
    end

    ENV1 -.->|"eval"| BM2
    ENV2 -.->|"eval"| BM1
```

## 导航

| 上一章 | 下一章 |
|--------|--------|
| [Chapter 7: 终端执行环境](../c07-terminal-environments/README.md) | [Chapter 9: Prompt 工程](../c09-prompt-engineering/README.md) |
