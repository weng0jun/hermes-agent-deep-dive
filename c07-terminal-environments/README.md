# Chapter 7: 终端环境与执行后端 -- Terminal Environments & Execution Backends

> Agent 的一切"动手"能力最终都需要一个执行层：在某个环境里跑一条 shell 命令或一段 Python 脚本。本章深入 Hermes 的终端后端抽象、7 种执行环境的实现差异，以及 `terminal_tool` / `code_execution_tool` 这两个最核心工具的内部机制。

## 本章结构

| 节 | 主题 | 核心问题 |
|---|------|---------|
| [7.1 后端抽象](./71-backend-abstraction.md) | BaseEnvironment 接口、7 种后端对比、文件同步 | 如何用统一的 `execute()` 接口屏蔽 local / Docker / SSH / Modal / Daytona / Singularity 的差异？ |
| [7.2 终端与代码执行](./72-terminal-code-execution.md) | terminal_tool 命令执行、code_execution_tool RPC 模式、安全沙箱 | 1,741 行的 terminal_tool 和 1,366 行的 code_execution_tool 各自解决什么问题？ |

## 关键数字

- **7 个** 终端后端实现（local / docker / ssh / daytona / singularity / modal / managed_modal）
- **3,285 行** `tools/environments/` 目录总代码量
- **1,741 行** `tools/terminal_tool.py` -- Agent 执行命令的核心工具
- **1,366 行** `tools/code_execution_tool.py` -- Python 脚本 RPC 执行
- **579 行** `tools/environments/base.py` -- 统一抽象基类
- **168 行** `tools/environments/file_sync.py` -- 远端文件同步管理器

## 与邻章的关系

- **Chapter 3 (Tool System)** 覆盖了工具注册和分类全景，本章深入终端执行这一最重要的工具类别，解析 `terminal` 和 `execute_code` 两个工具的完整内部实现。
- **Chapter 8 (RL Training)** 将覆盖强化学习训练，其 reward 计算依赖终端后端执行代码并获取结果，本章为其提供执行层基础。

## 核心架构图

```mermaid
graph TB
    subgraph Tools["工具层"]
        TT["terminal_tool<br/>(1,741 行)"]
        CE["code_execution_tool<br/>(1,366 行)"]
    end

    subgraph Backends["后端抽象层 (tools/environments/)"]
        BASE["BaseEnvironment<br/>execute() / init_session() / cleanup()"]
        BASE --> LOCAL["LocalEnvironment<br/>本地 bash 进程"]
        BASE --> DOCKER["DockerEnvironment<br/>安全加固容器"]
        BASE --> SSH["SSHEnvironment<br/>ControlMaster 连接"]
        BASE --> DAYTONA["DaytonaEnvironment<br/>云沙箱 SDK"]
        BASE --> SING["SingularityEnvironment<br/>HPC overlay 容器"]
        BASE --> MODAL["ModalEnvironment<br/>Modal SDK 直连"]
        BASE --> MMODAL["ManagedModalEnvironment<br/>Gateway 代理"]
    end

    subgraph Sync["文件同步层"]
        FS["FileSyncManager<br/>mtime + size 变更检测"]
        FS -.->|"SSH: tar pipe"| SSH
        FS -.->|"Daytona: SDK batch"| DAYTONA
        FS -.->|"Modal: tar-over-exec"| MODAL
    end

    TT -->|"_create_environment()"| BASE
    CE -->|"复用 terminal 后端"| BASE
    LOCAL -.->|"bind mount<br/>无需同步"| DOCKER
    LOCAL -.->|"bind mount"| SING
```

## 导航

| 上一章 | 下一章 |
|--------|--------|
| [Chapter 6: 网关与平台](../c06-gateway-platforms/README.md) | [Chapter 8: RL 训练](../c08-rl-training/README.md) |
