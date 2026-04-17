# 1.1 CLI 入口与命令路由

> Hermes 的 CLI 入口是一个 6058 行的单体文件 `hermes_cli/main.py`，它在 **argparse 解析之前** 就完成了 Profile 切换、环境变量加载和日志初始化。这种"模块加载即副作用"的设计是理解整个启动链的关键。

## 涉及的文件

| 文件 | 职责 | 规模 |
|------|------|------|
| `hermes_cli/main.py` | CLI 入口、子命令定义、命令处理函数 | 6058 行 |
| `hermes_cli/profiles.py` | Profile CRUD、别名管理、导入导出 | 1094 行 |
| `hermes_cli/env_loader.py` | .env 文件加载与消毒 | 94 行 |
| `hermes_constants.py` | HERMES_HOME 解析、路径常量 | 294 行 |
| `hermes_logging.py` | 集中式日志初始化 | -- |
| `pyproject.toml` | 入口点声明 `hermes = "hermes_cli.main:main"` | -- |

---

## 1. 入口点声明

`pyproject.toml` 通过 `[project.scripts]` 将 `hermes` 命令绑定到 `hermes_cli.main:main`：

```
# pyproject.toml
[project.scripts]
hermes = "hermes_cli.main:main"
```

当用户执行 `hermes` 时，Python 的 console_scripts 机制调用 `main()` 函数。但 `main.py` 的真正起点不是 `main()` 本身，而是模块级代码。

---

## 2. 模块加载阶段：argparse 之前的 4 个副作用

`main.py` 在模块级别（即 `import hermes_cli.main` 时）执行了 4 个关键操作。这些操作必须在 argparse 解析之前完成，因为很多被导入的模块会在导入时缓存 `HERMES_HOME` 路径。

```python
# file: hermes_cli/main.py:70-164

# 步骤 1: 添加项目根目录到 sys.path
PROJECT_ROOT = Path(__file__).parent.parent.resolve()
sys.path.insert(0, str(PROJECT_ROOT))

# 步骤 2: Profile 覆盖 -- 必须在任何 hermes 模块导入之前
_apply_profile_override()    # 第 83-138 行

# 步骤 3: 加载 .env 文件
from hermes_cli.env_loader import load_hermes_dotenv
load_hermes_dotenv(project_env=PROJECT_ROOT / '.env')

# 步骤 4: 初始化文件日志
from hermes_logging import setup_logging as _setup_logging
_setup_logging(mode="cli")

# 步骤 5 (可选): IPv4 强制
from hermes_cli.config import load_config as _load_config_early
_early_cfg = _load_config_early()
if _early_cfg.get("network", {}).get("force_ipv4"):
    _apply_ipv4(force=True)
```

> **设计洞察 -- 模块级副作用的代价与收益**
>
> 将 Profile 切换和 .env 加载放在模块级而非 `main()` 函数内，意味着 `import hermes_cli.main` 就会触发这些副作用。这是一个有意识的权衡：许多 Hermes 内部模块（如 `hermes_constants.py`）在模块级用 `os.getenv("HERMES_HOME")` 缓存路径常量，如果 Profile 切换发生在这些模块导入之后，所有路径都会指向错误的 Profile。模块级副作用确保了 HERMES_HOME 在任何缓存之前就已正确设置。

---

## 3. Profile 系统

### 3.1 Profile 解析流程

`_apply_profile_override()` 是整个启动链的第一个关键函数，它在 argparse 之前从 `sys.argv` 中手动提取 `--profile/-p` 参数：

```python
# file: hermes_cli/main.py:83-138 (简化)

def _apply_profile_override() -> None:
    argv = sys.argv[1:]
    profile_name = None

    # 1. 显式 -p/--profile 标志
    for i, arg in enumerate(argv):
        if arg in ("--profile", "-p") and i + 1 < len(argv):
            profile_name = argv[i + 1]
            break

    # 2. 回退到 sticky active_profile 文件
    if profile_name is None:
        active_path = get_default_hermes_root() / "active_profile"
        if active_path.exists():
            name = active_path.read_text().strip()
            if name and name != "default":
                profile_name = name

    # 3. 解析并设置 HERMES_HOME
    if profile_name is not None:
        hermes_home = resolve_profile_env(profile_name)
        os.environ["HERMES_HOME"] = hermes_home
        # 从 sys.argv 中剥离 --profile 标志
```

### 3.2 Profile 目录结构

每个 Profile 是一个完全独立的 HERMES_HOME 目录：

```
~/.hermes/                          # default Profile
    config.yaml
    .env
    SOUL.md
    memories/
    sessions/
    skills/
    ...
~/.hermes/profiles/
    coder/                          # 命名 Profile "coder"
        config.yaml                 # 独立的配置
        .env                        # 独立的 API Key
        SOUL.md                     # 独立的人格
        memories/MEMORY.md          # 独立的记忆
        home/                       # 子进程 HOME 隔离
        ...
    researcher/                     # 另一个 Profile
        ...
~/.hermes/active_profile            # sticky 默认 Profile 名
```

```mermaid
flowchart TD
    CMD["hermes -p coder chat"] --> PARSE["_apply_profile_override()"]
    CMD2["hermes chat"] --> PARSE
    
    PARSE --> CHK{显式 -p 标志?}
    CHK -->|Yes| RESOLVE["resolve_profile_env('coder')"]
    CHK -->|No| STICKY["读取 active_profile 文件"]
    STICKY --> HAS{文件存在?}
    HAS -->|Yes| RESOLVE
    HAS -->|No| DEFAULT["使用 ~/.hermes"]
    
    RESOLVE --> SET["os.environ['HERMES_HOME'] = path"]
    DEFAULT --> LOAD[".env / config.yaml 加载"]
    SET --> STRIP["从 sys.argv 剥离 -p 标志"]
    STRIP --> LOAD
```

### 3.3 Profile 别名机制

`hermes profile create coder` 除了创建目录，还会在 `~/.local/bin/` 生成一个 shell wrapper：

```bash
#!/bin/sh
exec hermes -p coder "$@"
```

这允许用户直接运行 `coder chat` 代替 `hermes -p coder chat`。别名创建会检查与保留名（`hermes`、`default`、`test` 等 6 个）和现有子命令（`chat`、`gateway`、`setup` 等 27 个）的冲突。

> **设计洞察 -- Profile 作为隔离边界**
>
> Profile 的隔离粒度覆盖了 API 凭证（`.env`）、人格指令（`SOUL.md`）、记忆（`memories/`）、会话（`sessions/`）、技能（`skills/`）甚至子进程的 HOME 目录（`home/`）。`home/` 子目录的存在意味着不同 Profile 可以拥有不同的 git 身份、SSH 密钥和 gh token。这比简单的配置切换更接近"虚拟用户"的概念。

---

## 4. 子命令路由

### 4.1 argparse 结构

`main()` 函数（第 4467 行）构建了一个两级 argparse 结构：

```
hermes
  |-- chat          (默认子命令)
  |-- model         (Provider + 模型选择)
  |-- gateway       (消息网关管理)
  |     |-- run / start / stop / restart / status / install / uninstall / setup
  |-- setup         (交互式设置向导)
  |-- login/logout  (OAuth 认证)
  |-- auth          (凭证池管理)
  |     |-- add / list / remove / reset
  |-- profile       (Profile 管理)
  |     |-- list / use / create / delete / show / alias / rename / export / import
  |-- cron          (定时任务)
  |     |-- list / create / edit / pause / resume / run / remove / status / tick
  |-- config        (配置查看/编辑)
  |-- status        (组件状态)
  |-- doctor        (诊断检查)
  |-- sessions      (会话管理)
  |-- tools         (工具配置)
  |-- skills        (技能管理)
  |-- mcp           (MCP 服务器配置)
  |-- webhook       (Webhook 订阅)
  |-- logs          (日志查看)
  |-- debug         (调试上传)
  |-- dump          (设置摘要)
  |-- acp           (ACP 服务器模式)
  |-- dashboard     (Web UI)
  |-- version / update / uninstall
  `-- completion    (Shell 补全)
```

### 4.2 默认命令分发

当用户不指定子命令时，`main()` 默认路由到 `cmd_chat()`：

```python
# file: hermes_cli/main.py:6037-6048

if args.command is None:
    args.query = None
    args.model = None
    args.provider = None
    args.toolsets = None
    args.verbose = False
    args.resume = None
    args.continue_last = None
    cmd_chat(args)
    return
```

### 4.3 容器模式拦截

在 argparse 解析之前，系统检查 NixOS 容器模式。如果检测到 `.container-mode` 文件，整个进程会被 `os.execvp()` 替换为容器内的 `hermes` 进程：

```python
# file: hermes_cli/main.py:6007-6013

container_info = get_container_exec_info()
if container_info:
    _exec_in_container(container_info, sys.argv[1:])
    # os.execvp 永不返回 -- 当前进程被替换
```

---

## 5. cmd_chat() 启动序列

`cmd_chat()`（第 676 行）是最核心的命令处理函数，它在调用 `cli_main()` 之前执行 4 个预检查：

```python
# file: hermes_cli/main.py:676-783 (简化)

def cmd_chat(args):
    # 1. 解析 --continue / --resume 会话恢复
    if args.continue_last:
        args.resume = _resolve_last_cli_session()

    # 2. 首次运行检测 -- 无 Provider 则引导 setup
    if not _has_any_provider_configured():
        print("Run:  hermes setup")
        cmd_setup(args)
        return

    # 3. 后台版本检查（非阻塞）
    prefetch_update_check()

    # 4. 同步 bundled skills（快速，跳过未变更的）
    sync_skills(quiet=True)

    # 5. 构建参数并调用 cli_main()
    kwargs = {
        "model": args.model,
        "provider": args.provider,
        "toolsets": args.toolsets,
        "skills": args.skills,
        "verbose": args.verbose,
        "query": args.query,
        "resume": args.resume,
        ...
    }
    cli_main(**kwargs)
```

`_has_any_provider_configured()` 是一个 93 行的检测函数（第 194-292 行），它按优先级检查 6 个凭证来源：环境变量、`.env` 文件、Provider Registry、auth.json（OAuth）、config.yaml 中的 Provider 配置、Claude Code OAuth 凭证。

---

## 6. 完整启动时序

```mermaid
sequenceDiagram
    participant U as 用户
    participant M as main.py 模块加载
    participant P as Profile 解析
    participant E as .env 加载
    participant A as argparse
    participant C as cmd_chat()
    participant CLI as cli_main()

    U->>M: hermes -p coder chat -q "hello"
    M->>P: _apply_profile_override()
    P->>P: 从 sys.argv 提取 -p coder
    P->>P: HERMES_HOME = ~/.hermes/profiles/coder
    P->>P: 从 sys.argv 剥离 -p coder
    M->>E: load_hermes_dotenv()
    E->>E: 加载 ~/.hermes/profiles/coder/.env (override=True)
    E->>E: 加载 PROJECT_ROOT/.env (填充缺失值)
    M->>M: setup_logging(mode="cli")
    M->>M: apply_ipv4_preference() (如配置)
    M->>A: parser.parse_args()
    A->>C: cmd_chat(args)
    C->>C: _has_any_provider_configured()
    C->>C: prefetch_update_check() [后台线程]
    C->>C: sync_skills(quiet=True)
    C->>CLI: cli_main(model=None, query="hello", ...)
    CLI->>CLI: _init_agent() -> AIAgent(55 个参数)
```

---

## 要点回顾

| 概念 | 细节 |
|------|------|
| 入口点 | `pyproject.toml` -> `hermes_cli.main:main` |
| 模块级副作用 | Profile 切换、.env 加载、日志初始化、IPv4 偏好 -- 全部在 argparse 之前 |
| Profile 系统 | 完全独立的 HERMES_HOME 目录，包含 config/env/memory/skills/home |
| Profile 解析优先级 | 显式 `-p` 标志 > `active_profile` 文件 > 默认 `~/.hermes` |
| 子命令总数 | 30+ 个，无子命令时默认路由到 `chat` |
| 容器拦截 | NixOS 容器模式在 argparse 之前用 `os.execvp()` 替换整个进程 |

---

[下一篇: 1.2 配置系统 ->](./12-config-system.md)

[返回章节目录](./README.md) | [上一章: c00 全局架构总览](../c00-project-overview/README.md)
