# 7.2 终端与代码执行 -- Terminal Tool & Code Execution

> **定位**: 本节深入 Hermes 最核心的两个工具 -- `terminal_tool`（1,741 行）负责执行 shell 命令，`code_execution_tool`（1,366 行）负责运行 Python 脚本并通过 RPC 回调其他工具。前者是 Agent "动手"的直接通道，后者是 Agent "编程式推理"（Programmatic Tool Calling）的实现。

## 涉及的文件

| 文件 | 角色 | 行数 |
|------|------|------|
| `tools/terminal_tool.py` | terminal 工具：命令执行、后端管理、安全审批 | 1,741 |
| `tools/code_execution_tool.py` | execute_code 工具：Python RPC 沙箱 | 1,366 |
| `tools/approval.py` | 危险命令审批系统 | -- |
| `tools/interrupt.py` | 全局中断事件 | -- |
| `tools/env_passthrough.py` | 环境变量白名单传递 | -- |

---

## 1. terminal_tool -- Agent 的 Shell 接口

### 1.1 函数签名与调用链

`terminal_tool()` 的完整签名（`terminal_tool.py:1105-1115`）：

```python
def terminal_tool(
    command: str,
    background: bool = False,
    timeout: Optional[int] = None,
    task_id: Optional[str] = None,
    force: bool = False,
    workdir: Optional[str] = None,
    pty: bool = False,
    notify_on_complete: bool = False,
    watch_patterns: Optional[List[str]] = None,
) -> str:  # 返回 JSON 字符串
```

内部调用链：

```mermaid
flowchart TD
    ENTRY["terminal_tool(command)"]
    GUARD["_check_all_guards(command, env_type)<br/>危险命令检查 + 审批"]
    WDCHK["_validate_workdir(workdir)<br/>路径字符白名单"]
    CONFIG["_get_env_config()<br/>读取环境变量配置"]
    POOL["_active_environments[task_id]<br/>环境池查找或创建"]
    CREATE["_create_environment()<br/>工厂: 根据 env_type 实例化"]
    EXEC["env.execute(command, cwd, timeout)<br/>统一执行接口"]
    RESULT["JSON: {output, exit_code, error}"]

    ENTRY --> CONFIG
    CONFIG --> GUARD
    GUARD -->|denied| RESULT
    GUARD -->|allowed| WDCHK
    WDCHK -->|invalid| RESULT
    WDCHK -->|valid| POOL
    POOL -->|miss| CREATE
    POOL -->|hit| EXEC
    CREATE --> EXEC
    EXEC --> RESULT
```

### 1.2 安全防线

terminal_tool 在命令到达后端之前设置了多层安全防线：

**第一层 -- 输入验证**: 检查 command 是否为字符串，workdir 是否只含安全字符（`terminal_tool.py:153-175`）。workdir 使用字符白名单 `_WORKDIR_SAFE_RE`，只允许字母、数字、路径分隔符等，从根本上阻断 shell 注入。

**第二层 -- 危险命令审批**: `_check_all_guards()`（`terminal_tool.py:144-147`）委托给 `tools/approval.py` 的统一守卫系统，检测 `rm -rf /`、`mkfs`、`dd` 等破坏性命令，触发用户交互式审批。

**第三层 -- 超时硬限**: 前台命令受 `FOREGROUND_MAX_TIMEOUT`（默认 600 秒）限制（`terminal_tool.py:76`），超过此值会被拒绝执行并建议使用 `background=true`。

**第四层 -- sudo 密码管理**: `_transform_sudo_command()` 将 `sudo xxx` 转换为 `echo $password | sudo -S xxx`，密码来源优先级为：会话缓存 > 环境变量 `SUDO_PASSWORD` > 交互式提示。密码在会话内缓存（`_cached_sudo_password`），不持久化到磁盘。

**第五层 -- 环境变量隔离**: 本地后端通过 `_HERMES_PROVIDER_ENV_BLOCKLIST`（60+ 项，`local.py:19-104`）过滤 API Key、Token 等敏感变量，防止 Agent 生成的命令泄露凭证。

### 1.3 后台任务与通知

`background=True` 时，命令在独立线程中执行，立即返回 PID。两个增强参数：

- `notify_on_complete=True`: 进程退出时自动向 Agent 投递通知
- `watch_patterns`: 监控后台输出，匹配到指定字符串时触发通知（如 `["Server started", "Error"]`）

### 1.4 环境池化

`_active_environments` 字典以 `task_id` 为键缓存后端实例（`terminal_tool.py:1204-1207`）。创建新环境时使用双重检查锁（per-task lock），防止并发 tool call 重复创建沙箱（`terminal_tool.py:1212-1230`）。后台清理线程在空闲一段时间后自动回收。

> **设计洞察 -- 工厂模式 + 延迟导入**: `_create_environment()`（`terminal_tool.py:685-807`）是一个典型的工厂函数，但有一个关键细节 -- 每种远端后端的 import 语句都放在对应的 `elif` 分支内部（如 `from tools.environments.daytona import DaytonaEnvironment`）。这意味着如果用户只使用 Docker 后端，Daytona SDK、Modal SDK 等完全不会被加载。对于一个支持 7 种后端的系统来说，这种延迟导入策略避免了"安装所有 SDK 才能启动"的问题，大幅降低了部署门槛。

---

## 2. code_execution_tool -- 编程式工具调用 (PTC)

### 2.1 解决什么问题

传统 Agent 循环中，每次工具调用需要一轮 LLM 推理。如果任务需要"搜索文件 -> 读取内容 -> 修改 -> 写回"四步，就需要四次 LLM 交互。`execute_code` 让 LLM 一次性写出一段 Python 脚本，在脚本中通过 RPC 调用 Hermes 工具，将 N 步操作折叠为 1 次推理。

### 2.2 双传输架构

```mermaid
graph TB
    subgraph Local["本地路径 (UDS)"]
        direction TB
        L1["1. 生成 hermes_tools.py<br/>UDS stub 函数"]
        L2["2. 创建 Unix Domain Socket<br/>启动 RPC 服务线程"]
        L3["3. spawn python3 script.py<br/>子进程"]
        L4["4. script 调用 hermes_tools.terminal()<br/>通过 UDS 发送 JSON"]
        L5["5. 父进程 dispatch<br/>调用真正的 tool 函数"]
        L1 --> L2 --> L3 --> L4 --> L5
    end

    subgraph Remote["远端路径 (File RPC)"]
        direction TB
        R1["1. 生成 hermes_tools.py<br/>file-based stub 函数"]
        R2["2. 将两个 .py 文件<br/>传输到远端"]
        R3["3. env.execute() 运行脚本<br/>在 Docker/SSH/Modal 里"]
        R4["4. script 写 req_000001 文件<br/>轮询 res_000001 文件"]
        R5["5. 父进程轮询 req 文件<br/>dispatch 后写 res 文件"]
        R1 --> R2 --> R3 --> R4 --> R5
    end
```

路径选择逻辑（`code_execution_tool.py:919-923`）：

```python
env_type = _get_env_config()["env_type"]
if env_type != "local":
    return _execute_remote(code, task_id, enabled_tools)
# 否则走本地 UDS 路径
```

### 2.3 Stub 生成器

`generate_hermes_tools_module()`（`code_execution_tool.py:130-162`）根据当前会话启用的工具集动态生成 `hermes_tools.py` 源码。沙箱内只允许 7 种工具（`code_execution_tool.py:56-64`）：

```python
SANDBOX_ALLOWED_TOOLS = frozenset([
    "web_search", "web_extract",
    "read_file", "write_file", "search_files",
    "patch", "terminal",
])
```

生成的 stub 函数签名保持与原始工具一致（如 `def read_file(path, offset=1, limit=500)`），LLM 写代码时就像调用本地 Python 函数，感知不到底层 RPC 传输。

### 2.4 UDS 传输 (本地)

本地路径的 RPC 使用 Unix Domain Socket（`code_execution_tool.py:207-244`）：

1. 父进程创建 UDS 并监听
2. 子进程通过环境变量 `HERMES_RPC_SOCKET` 获取 socket 路径
3. 子进程的 `_call()` 函数将 tool 调用序列化为 `{"tool": name, "args": {...}}\n`
4. 父进程的 `_rpc_server_loop()` 读取请求、dispatch、返回 JSON 响应

macOS 的 AF_UNIX 路径限制为 104 字节，代码特别处理了这个问题：在 macOS 上 socket 文件放在 `/tmp` 而非默认的 `/var/folders/...` 长路径下（`code_execution_tool.py:947-948`）。

### 2.5 File-based RPC (远端)

远端后端无法使用 UDS（父子进程在不同机器上）。`_execute_remote()`（`code_execution_tool.py:706-785`）实现了基于文件的 RPC：

1. 在远端创建 `hermes_exec_{id}/rpc/` 目录
2. 脚本写入 `req_000001` 请求文件（原子写入：先写 `.tmp` 再 `rename`）
3. 父进程的 `_rpc_poll_loop` 通过 `env.execute("ls rpc/")` 轮询请求文件
4. 读取请求、dispatch、将响应写入 `res_000001`
5. 脚本轮询响应文件，自适应退避（50ms 起步，最大 250ms）

### 2.6 安全沙箱

code_execution_tool 的安全模型：

**凭证隔离**: 子进程环境变量经过严格过滤（`code_execution_tool.py:989-1010`）。只传递 `PATH`、`HOME`、`LANG` 等安全前缀的变量，任何名字包含 `KEY`、`TOKEN`、`SECRET` 等子串的变量都被阻断。

**工具限制**: 沙箱只能调用 7 种白名单工具，`terminal` 调用中禁止 `background`、`pty` 等参数（`code_execution_tool.py:304`）。

**资源限制**: 超时默认 300 秒（`DEFAULT_TIMEOUT`），单次执行最多 50 次工具调用（`DEFAULT_MAX_TOOL_CALLS`），stdout 限制 50KB（`MAX_STDOUT_BYTES`）。

**输出隔离**: 中间工具调用的结果不进入 LLM 上下文窗口，只有脚本的 stdout 被返回。这既节省 token，又防止注入。

> **设计洞察 -- RPC 的信任边界**: `execute_code` 的两种传输模式（UDS vs File RPC）看似只是技术实现差异，实则体现了不同的信任模型。UDS 路径中，子进程和父进程在同一台机器上，RPC 走内核 socket，延迟微秒级。File RPC 路径中，脚本在远端沙箱里跑，RPC 要穿越网络（通过 `env.execute()` 执行 ls/cat），延迟可能达到秒级。Hermes 通过自适应轮询间隔（`poll_interval = min(poll_interval * 1.2, 0.25)`）在两种场景下都保持合理的响应性。而安全约束完全一致 -- 无论本地还是远端，沙箱内的脚本都只能通过 RPC 调用白名单工具，不能直接接触 API Key。

---

## 3. 便利函数库

`generate_hermes_tools_module()` 生成的 stub 文件不仅包含 RPC 函数，还嵌入了三个便利函数（`code_execution_tool.py:167-203`）：

| 函数 | 用途 | 解决的痛点 |
|------|------|-----------|
| `json_parse(text)` | `json.loads(text, strict=False)` | terminal 输出可能包含制表符/换行，strict 模式会报错 |
| `shell_quote(s)` | `shlex.quote(s)` | 防止动态内容注入 shell 命令 |
| `retry(fn, max_attempts, delay)` | 指数退避重试 | 网络错误、API 限流等瞬时故障 |

这些函数预置在 `hermes_tools.py` 中，LLM 写脚本时可以直接使用，无需额外 import。

---

## 4. terminal_tool 与 execute_code 的协作

两个工具共享同一个后端池。`execute_code` 在远端路径中通过 `_get_or_create_env(task_id)` 获取 terminal_tool 已创建的环境实例，避免重复创建沙箱。

```mermaid
graph LR
    LLM["LLM"]
    TT["terminal_tool<br/>'ls -la'"]
    CE["execute_code<br/>'Python 脚本'"]
    POOL["_active_environments<br/>{task_id: env}"]
    ENV["DockerEnvironment<br/>(或其他后端)"]

    LLM -->|tool_call| TT
    LLM -->|tool_call| CE
    TT --> POOL
    CE --> POOL
    POOL --> ENV
    ENV -->|execute()| SHELL["bash -c ..."]
```

典型场景：LLM 先用 `terminal` 安装依赖（`pip install pandas`），然后用 `execute_code` 写一段数据分析脚本。两次调用命中同一个 Docker 容器，pip 安装的包在第二次调用时可用。

---

## 5. 完整数据流

以一次 Docker 后端的 `execute_code` 调用为例：

```
1. LLM 生成 tool_call: execute_code(code="import hermes_tools; ...")
2. code_execution_tool.execute_code() 检查 env_type == "docker"
3. _execute_remote():
   a. 生成 hermes_tools.py (file-based transport)
   b. 通过 env.execute("cat > ...") 将文件传到容器内
   c. 启动 _rpc_poll_loop 线程
   d. env.execute("python3 script.py") 在容器内运行脚本
4. 脚本内 hermes_tools.read_file("/workspace/data.csv"):
   a. 写入 req_000001 到容器内 rpc/ 目录
   b. 父进程 _rpc_poll_loop 通过 docker exec ls 发现请求
   c. 父进程 docker exec cat 读取请求内容
   d. 父进程 dispatch: handle_function_call("read_file", ...)
   e. 父进程 docker exec 写入 res_000001
   f. 脚本读取响应，继续执行
5. 脚本 print(result) 到 stdout
6. execute_code 收集 stdout, 返回 JSON 给 LLM
```

---

## 小结

`terminal_tool` 和 `code_execution_tool` 分别解决了"执行一条命令"和"执行一段程序"两个层次的问题。terminal_tool 是 Agent 与外部世界交互的基础管道，安全防线从输入验证到环境变量隔离共五层。code_execution_tool 在其上构建了 Programmatic Tool Calling 能力，通过 UDS / File RPC 双传输架构让 Agent 能够在一次推理中完成复杂的多步操作，同时维持与单步调用一致的安全约束。

---

## 导航

| 上一节 | 下一章 |
|--------|--------|
| [7.1 后端抽象](./71-backend-abstraction.md) | [Chapter 8: RL 训练](../c08-rl-training/README.md) |
