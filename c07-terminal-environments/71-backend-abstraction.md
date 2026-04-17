# 7.1 后端抽象 -- Backend Abstraction

> **定位**: 本节解析 Hermes 如何用一个 579 行的抽象基类 `BaseEnvironment` 统一 7 种截然不同的执行后端，以及文件同步层如何让远端环境"看到"宿主机的凭证和技能文件。

## 涉及的文件

| 文件 | 角色 | 行数 |
|------|------|------|
| `tools/environments/base.py` | BaseEnvironment 抽象基类，统一执行流 | 579 |
| `tools/environments/local.py` | 本地 bash 执行，环境变量隔离 | 314 |
| `tools/environments/docker.py` | 安全加固 Docker 容器 | 560 |
| `tools/environments/ssh.py` | SSH ControlMaster 远程执行 | 258 |
| `tools/environments/daytona.py` | Daytona 云沙箱 SDK | 229 |
| `tools/environments/singularity.py` | Singularity/Apptainer HPC 容器 | 262 |
| `tools/environments/modal.py` | Modal SDK 直连沙箱 | 434 |
| `tools/environments/managed_modal.py` | Gateway 代理的 Modal 沙箱 | 282 |
| `tools/environments/modal_utils.py` | Modal 通用执行流 | 186 |
| `tools/environments/file_sync.py` | 远端文件同步管理器 | 168 |
| `tools/tool_backend_helpers.py` | 后端选择辅助（Modal mode 解析等） | 90 |

---

## 1. BaseEnvironment: 统一的执行合约

所有后端共享同一个公共接口 -- `execute()` 方法。调用者不需要知道命令是在本地 bash 里跑，还是在大洋彼岸的 Docker 容器里跑。

### 核心协议

```
BaseEnvironment (ABC)
  |-- __init__(cwd, timeout, env)     # 初始化会话
  |-- init_session()                  # 捕获 login shell 快照
  |-- execute(command, cwd, timeout, stdin_data) -> {output, returncode}
  |-- cleanup()                       # 释放后端资源
```

`execute()` 方法内部的标准流程（`base.py:519-558`）：

```
_before_execute()           # Hook: 远端后端触发文件同步
    |
_prepare_command(command)   # 处理 sudo 密码注入
    |
_wrap_command(cmd, cwd)     # 包装: source snapshot -> cd -> eval -> re-dump env -> CWD marker
    |
_run_bash(wrapped, ...)     # [抽象] 子类实现: 启动 bash 进程
    |
_wait_for_process(proc)     # 统一的 poll 循环: interrupt 检查 + 超时 + stdout drain
    |
_update_cwd(result)         # 提取 CWD marker, 更新 self.cwd
```

### Session Snapshot 机制

每条命令都在一个全新的 bash 进程中执行（spawn-per-call 模型），但用户期望 `export FOO=bar` 能在后续命令中生效。Hermes 的解决方案是 **Session Snapshot**（`base.py:289-325`）：

1. `init_session()` 用 `bash -l` 启动一次 login shell
2. 通过 `export -p`、`declare -f`、`alias -p` 将环境变量、函数、别名全部导出到一个临时脚本
3. 后续每条命令先 `source` 这个快照文件，执行完后再 `export -p` 覆盖回去

这种"执行前恢复、执行后保存"的模式让无状态的 spawn-per-call 看起来像有状态的持久 shell。

### ProcessHandle 协议与 _ThreadedProcessHandle

本地后端直接返回 `subprocess.Popen`，它天然满足 `ProcessHandle` 协议。但 SDK 后端（Modal、Daytona）的 API 是阻塞式的 `exec() -> (output, exit_code)`，没有流式 stdout。`_ThreadedProcessHandle`（`base.py:143-209`）用一个后台线程 + `os.pipe()` 将阻塞调用适配为 `ProcessHandle` 接口：

```mermaid
sequenceDiagram
    participant Caller as execute()
    participant TPH as _ThreadedProcessHandle
    participant Worker as Background Thread
    participant SDK as Modal/Daytona SDK

    Caller->>TPH: __init__(exec_fn, cancel_fn)
    TPH->>Worker: start thread
    Worker->>SDK: exec_fn() -- blocking
    Note over Worker: 写入 os.pipe(write_fd)
    Caller->>TPH: _wait_for_process() polls
    TPH-->>Caller: stdout via pipe, returncode
```

> **设计洞察 -- ProcessHandle 的鸭子类型 (Duck Typing)**: `ProcessHandle` 被定义为 `Protocol`（`base.py:125-140`）而非 `ABC`。`subprocess.Popen` 无需修改就自动满足协议，`_ThreadedProcessHandle` 也只需实现 `poll() / kill() / wait() / stdout / returncode` 五个成员。这种 structural subtyping 避免了在标准库类上做 monkey-patch 或 wrapper，是 Python Protocol 的经典应用场景。

### CWD 跟踪: 双通道策略

命令执行后需要知道当前工作目录。Hermes 采用双通道策略（`base.py:330-365`, `base.py:463-499`）：

- **本地后端**: 命令结尾写 `pwd -P > /tmp/hermes-cwd-xxx.txt`，`_update_cwd()` 直接读文件（`local.py:296-306`）-- 零额外开销
- **远端后端**: 命令结尾输出 `__HERMES_CWD_xxx__/path__HERMES_CWD_xxx__` marker，`_extract_cwd_from_output()` 从 stdout 中解析并剥离 marker

---

## 2. 七种后端对比

| 后端 | 隔离级别 | 持久化 | 文件同步 | stdin 模式 | 典型场景 |
|------|---------|--------|---------|-----------|---------|
| **Local** | 进程级 | N/A | 不需要 | pipe | 开发、CLI 交互 |
| **Docker** | 容器级 | bind mount | 不需要 | pipe | 安全沙箱、CI |
| **SSH** | 机器级 | 远端文件系统 | FileSyncManager (tar pipe) | pipe | 远程服务器 |
| **Daytona** | 云沙箱 | SDK 管理 | FileSyncManager (SDK batch) | heredoc | 云端开发 |
| **Singularity** | 容器级 | overlay dir | 不需要 | pipe | HPC 集群 |
| **Modal** | 云沙箱 | snapshot 快照 | FileSyncManager (tar-over-exec) | heredoc | 云端 GPU |
| **ManagedModal** | 云沙箱 (Gateway) | Gateway 管理 | 不需要 | heredoc | SaaS 托管 |

### 2.1 LocalEnvironment -- 进程隔离与秘钥过滤

Local 后端的核心安全措施是 **环境变量阻断**。`_build_provider_env_blocklist()`（`local.py:19-104`）构建了一个包含 60+ 项的冻结集合，涵盖所有 LLM API Key、消息平台 Token、数据库凭证等敏感变量。每次 spawn 子进程时，`_make_run_env()`（`local.py:186-213`）会过滤掉这些变量，防止 Agent 生成的命令意外泄露宿主机凭证。

进程终止使用 **进程组 kill**（`local.py:278-294`）：先 `os.killpg(pgid, SIGTERM)`，1 秒后未退出则 `SIGKILL`，确保命令的子进程（如后台 server）不会成为孤儿。

### 2.2 DockerEnvironment -- 安全加固容器

Docker 后端的安全硬化在代码中以常量形式固化（`docker.py:128-145`）：

```python
_SECURITY_ARGS = [
    "--cap-drop", "ALL",           # 删除所有 Linux capabilities
    "--cap-add", "DAC_OVERRIDE",   # 允许 root 写入 bind mount 目录
    "--cap-add", "CHOWN",          # 允许 pip/npm 设置文件权限
    "--cap-add", "FOWNER",
    "--security-opt", "no-new-privileges",  # 禁止提权
    "--pids-limit", "256",                  # 进程数上限
    "--tmpfs", "/tmp:rw,nosuid,size=512m",  # 限制 /tmp 大小
]
```

持久化采用 bind mount 策略：workspace 和 home 目录挂载到 `{HERMES_HOME}/sandboxes/docker/{task_id}/`，容器重建后数据不丢失。非持久模式则使用 tmpfs -- 纯内存文件系统，cleanup 后自动消失。

### 2.3 SSHEnvironment -- ControlMaster 连接复用

SSH 后端用 OpenSSH ControlMaster 复用 TCP 连接（`ssh.py:66-81`），所有 `_run_bash()` 调用共享同一条 SSH 通道：

```
ssh -o ControlPath=/tmp/hermes-ssh/user@host:22.sock
    -o ControlMaster=auto
    -o ControlPersist=300     # 连接空闲 5 分钟后关闭
    -o BatchMode=yes          # 禁止交互式提示
```

文件同步通过 **tar-over-SSH** 批量传输（`ssh.py:141-217`）：将所有待上传文件通过 symlink 暂存到临时目录，`tar -chf -` 打包后管道传给 `ssh ... tar xf -`，一次 TCP 流完成全部传输，避免了逐文件 scp 的 O(N) 开销。

### 2.4 DaytonaEnvironment -- SDK 驱动的云沙箱

Daytona 后端通过 Python SDK 管理云端沙箱生命周期（`daytona.py:39-139`）。`_stdin_mode = "heredoc"` 表明 stdin 数据以 heredoc 形式嵌入命令字符串（因为 SDK exec 不支持 stdin 管道）。

持久化逻辑：cleanup 时 `_sandbox.stop()` 而非 `_sandbox.delete()`，下次创建时先尝试 `_daytona.get(sandbox_name)` 恢复已有沙箱。

### 2.5 Modal 双模式 -- Direct 与 Managed

Modal 后端有两种运行模式，由 `tool_backend_helpers.py:48-81` 的 `resolve_modal_backend_state()` 解析：

- **Direct** (`modal.py`): Agent 进程直接持有 Modal Token，通过 `Sandbox.create()` + `Sandbox.exec()` 与 Modal 交互
- **Managed** (`managed_modal.py`): Agent 通过 Gateway HTTP API 间接操作 Modal 沙箱，Token 由 Gateway 持有

自动选择逻辑（`auto` 模式）：managed 可用时优先 managed，否则回退到 direct。

> **设计洞察 -- heredoc 作为 stdin 的透明降级**: SDK 后端（Modal、Daytona）的 exec API 通常不支持 stdin 管道。Hermes 通过 `_stdin_mode = "heredoc"` 标记这类后端，在 `execute()` 中自动将 stdin 数据转为 shell heredoc 嵌入命令字符串（`base.py:372-376`）。调用者完全感知不到差异 -- 统一的 `execute(command, stdin_data=...)` 接口在所有后端上行为一致。这种"在抽象层内部做降级"的策略是经典的 Adapter Pattern 应用。

---

## 3. 文件同步层 -- FileSyncManager

远端后端（SSH、Modal、Daytona）的文件系统与宿主机隔离，Agent 的凭证文件、Skill 脚本、缓存媒体等需要"推送"到远端。`FileSyncManager`（`file_sync.py:74-168`）是统一的同步引擎。

### 架构

```mermaid
graph LR
    subgraph Host["宿主机"]
        CRED["~/.hermes/credentials/*"]
        SKILL["~/.hermes/skills/*"]
        CACHE["~/.hermes/cache/*"]
    end

    FSM["FileSyncManager<br/>mtime+size 变更检测<br/>5s 速率限制"]

    subgraph Remote["远端环境"]
        RCRED["~/.hermes/credentials/*"]
        RSKILL["~/.hermes/skills/*"]
        RCACHE["~/.hermes/cache/*"]
    end

    CRED --> FSM
    SKILL --> FSM
    CACHE --> FSM
    FSM -->|"upload_fn / bulk_upload_fn"| RCRED
    FSM -->|"upload_fn / bulk_upload_fn"| RSKILL
    FSM -->|"upload_fn / bulk_upload_fn"| RCACHE
    FSM -->|"delete_fn"| Remote
```

### 变更检测

`sync()` 的工作流（`file_sync.py:101-168`）：

1. 调用 `get_files_fn()` 获取当前应同步的文件列表 `[(host_path, remote_path), ...]`
2. 对每个文件检查 `(mtime, size)` 是否与上次同步时一致
3. 收集变更文件（`to_upload`）和已删除文件（`to_delete`）
4. 优先使用 `bulk_upload_fn` 批量上传，回退到逐文件 `upload_fn`
5. 批量删除远端多余文件
6. **事务性提交**: 所有操作成功后才更新内部状态；任一失败则回滚到上次快照

速率限制: 每次 `sync()` 后记录时间戳，后续调用在 5 秒内直接返回（`_SYNC_INTERVAL_SECONDS = 5.0`），避免高频 `execute()` 调用导致的同步风暴。

### 后端特化的传输回调

| 后端 | upload_fn | bulk_upload_fn | delete_fn |
|------|-----------|----------------|-----------|
| SSH | scp 单文件 | tar pipe 流式传输 | ssh rm -f 批量 |
| Daytona | SDK upload_file | SDK upload_files (multipart POST) | SDK exec rm |
| Modal | exec + base64 写入 | tar 打包 + exec 解压 | exec rm |

### 不需要同步的后端

Docker 和 Singularity 使用 bind mount，宿主机文件系统直接在容器内可见。Local 后端更不需要 -- 它就运行在宿主机上。这三个后端的 `_before_execute()` 是空操作。

---

## 4. 后端切换机制

### 环境变量驱动

`terminal_tool.py` 的 `_get_env_config()`（`terminal_tool.py:597-673`）从环境变量读取后端配置：

| 环境变量 | 默认值 | 作用 |
|---------|--------|------|
| `TERMINAL_ENV` | `"local"` | 选择后端类型 |
| `TERMINAL_DOCKER_IMAGE` | `nikolaik/python-nodejs:python3.11-nodejs20` | Docker 镜像 |
| `TERMINAL_CONTAINER_CPU` | `1` | 容器 CPU 核数 |
| `TERMINAL_CONTAINER_MEMORY` | `5120` (MB) | 容器内存 |
| `TERMINAL_CONTAINER_DISK` | `51200` (MB) | 容器磁盘 |
| `TERMINAL_CONTAINER_PERSISTENT` | `true` | 是否持久化文件系统 |
| `TERMINAL_SSH_HOST` / `_USER` / `_PORT` | -- | SSH 连接参数 |
| `TERMINAL_MODAL_MODE` | `auto` | Modal 子模式选择 |

### _create_environment 工厂

`_create_environment()`（`terminal_tool.py:685-807`）是后端实例化的工厂函数，根据 `env_type` 参数分派到不同的 Environment 类。值得注意的是所有远端后端的 SDK 依赖都是延迟导入的 -- `from tools.environments.daytona import DaytonaEnvironment` 只在 `env_type == "daytona"` 时才执行，避免未安装 SDK 时影响其他后端。

### 环境池化与生命周期

`terminal_tool` 维护一个全局字典 `_active_environments`，以 `task_id` 为键缓存后端实例。同一 task 的多次命令调用复用同一个后端（同一个 Docker 容器 / SSH 连接 / Modal 沙箱），避免反复创建的开销。后台清理线程在空闲超时后自动 `cleanup()`。

---

## 小结

`tools/environments/` 的设计核心是 **一个接口统一七种后端**。BaseEnvironment 的 `execute()` 方法封装了会话快照恢复、命令包装、进程等待、CWD 追踪的完整流程，子类只需实现 `_run_bash()` 和 `cleanup()` 两个方法。文件同步层则以回调注入的方式适配了 SSH/Modal/Daytona 三种截然不同的文件传输协议，让"远端看起来和本地一样"成为可能。

---

## 导航

| 上一节 | 下一节 |
|--------|--------|
| [Chapter 7 README](./README.md) | [7.2 终端与代码执行](./72-terminal-code-execution.md) |
