# 0.2 启动流程概览

> 从用户在终端敲下 `hermes` 到一个完整的 Agent 会话就绪，中间经历了 Profile 解析、环境加载、配置合并、Provider 校验、Agent 实例化等多个阶段。本节以 `hermes chat` 为主线，梳理整条启动链路的关键节点。

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `hermes_cli/main.py` | CLI 入口，argparse 子命令路由，`cmd_chat()` 等命令函数 |
| `hermes_constants.py` | `HERMES_HOME` 路径解析、环境检测（WSL/Docker/Termux）、well-known paths |
| `hermes_cli/config.py` | `load_config()` 读取 config.yaml，`DEFAULT_CONFIG` 合并逻辑 |
| `hermes_cli/env_loader.py` | `load_hermes_dotenv()` 加载 `.env` 文件 |
| `hermes_cli/profiles.py` | `resolve_profile_env()` 将 `--profile` 映射为 `HERMES_HOME` |
| `run_agent.py` | `AIAgent.__init__()` 60+ 参数的 Agent 实例化 |
| `agent/prompt_builder.py` | `load_soul_md()` 加载 SOUL.md 身份文件 |
| `cli.py` | `main()` 交互式会话循环 |

---

## 启动序列总览

```mermaid
flowchart TD
    A["用户输入 hermes [chat]"] --> B["_apply_profile_override()"]
    B --> C["设置 HERMES_HOME 环境变量"]
    C --> D["load_hermes_dotenv()"]
    D --> E["setup_logging(mode='cli')"]
    E --> F["apply_ipv4_preference()"]
    F --> G["argparse 解析子命令"]
    G --> H{command?}
    H -->|None / chat| I["cmd_chat(args)"]
    H -->|setup| J["cmd_setup()"]
    H -->|gateway| K["cmd_gateway()"]
    H -->|其他| L["args.func(args)"]
    I --> M["_has_any_provider_configured()"]
    M -->|未配置| N["引导 hermes setup"]
    M -->|已配置| O["sync_skills() + prefetch_update_check()"]
    O --> P["cli_main() -> AIAgent.__init__()"]
    P --> Q["加载 SOUL.md / config.yaml / 工具集"]
    Q --> R["会话就绪，等待用户输入"]
```

---

## 阶段一：Profile 解析（模块导入前）

启动链的第一步发生在 `hermes_cli/main.py` 顶层作用域，**早于任何 hermes 模块的 import**。这是整个设计中最关键的时序约束：

```python
# hermes_cli/main.py (module-level execution)
_apply_profile_override()   # 必须在 import 之前执行
```

`_apply_profile_override()` 按以下优先级确定 Profile：

1. **显式标志** -- `--profile coder` 或 `-p coder`，从 `sys.argv` 中提取并剥离
2. **粘性默认** -- 读取 `~/.hermes/active_profile` 文件，若内容不为 `default` 则激活
3. **无 Profile** -- 使用默认的 `~/.hermes`

确定 Profile 名称后，调用 `resolve_profile_env(profile_name)` 将其转换为具体目录路径（如 `~/.hermes/profiles/coder`），然后写入 `os.environ["HERMES_HOME"]`。

> **设计洞察 -- 为何 Profile 必须在 import 前解析**
>
> Hermes 的多个模块在顶层作用域缓存了 `HERMES_HOME` 的值（如 `hermes_constants.get_hermes_home()` 在模块级别被调用）。如果 Profile 解析延迟到 argparse 之后，这些模块已经用错误的默认路径完成了初始化。`_apply_profile_override()` 直接操作 `sys.argv` 和 `os.environ`，是一种"先于框架"的 bootstrapping 手法，确保后续所有路径解析都指向正确的 Profile 目录。

---

## 阶段二：环境与配置加载

Profile 确定后，紧接着执行三个初始化步骤：

### 2.1 加载 .env

```python
from hermes_cli.env_loader import load_hermes_dotenv
load_hermes_dotenv(project_env=PROJECT_ROOT / '.env')
```

`load_hermes_dotenv()` 的加载策略：

- **`{HERMES_HOME}/.env`** -- 用户级环境文件，以 `override=True` 模式加载，覆盖 shell 中的陈旧导出值
- **项目根目录 `.env`** -- 开发回退，仅在用户 `.env` 存在时以 `override=False` 填充缺失值
- 加载前会调用 `_sanitize_env_file_if_needed()` 修复损坏的 `.env` 文件（如多个 KEY=VALUE 拼接在同一行）

### 2.2 初始化日志

```python
from hermes_logging import setup_logging as _setup_logging
_setup_logging(mode="cli")
```

所有 `hermes` 子命令（chat / setup / gateway / config）共享同一套日志配置，写入 `agent.log` 和 `errors.log`。

### 2.3 IPv4 偏好

```python
from hermes_cli.config import load_config as _load_config_early
_early_cfg = _load_config_early()
if _early_cfg.get("network", {}).get("force_ipv4"):
    apply_ipv4_preference(force=True)
```

在 IPv6 不可达的服务器上，Python 默认先尝试 AAAA 记录会导致超时。此步骤 monkey-patch `socket.getaddrinfo` 强制走 IPv4。

---

## 阶段三：子命令路由

`main()` 函数使用 `argparse` 构建子命令树。路由逻辑有一个重要的兜底规则：

```python
# 无子命令时默认进入 chat
if args.command is None:
    cmd_chat(args)
    return
```

这意味着用户直接运行 `hermes` 等价于 `hermes chat`。同样，`--resume` 和 `--continue` 标志也会隐式路由到 `cmd_chat`。

主要子命令映射：

| 子命令 | 处理函数 | 说明 |
|--------|----------|------|
| (无) / `chat` | `cmd_chat()` | 交互式对话 |
| `setup` | `cmd_setup()` | 配置向导 |
| `gateway` | `cmd_gateway()` | 消息网关管理 |
| `config` | `cmd_config()` | 配置查看/编辑 |
| `model` | `cmd_model()` | 模型选择 TUI |
| `tools` | `cmd_tools()` | 工具集管理 TUI |
| `profile` | `cmd_profile()` | Profile CRUD |

---

## 阶段四：Provider 校验与 Agent 初始化

`cmd_chat()` 在启动对话前执行一道关键守卫：

```python
if not _has_any_provider_configured():
    # 引导用户运行 hermes setup
```

`_has_any_provider_configured()` 依次检查：
1. 环境变量中的 API Key（`OPENAI_API_KEY`、`ANTHROPIC_API_KEY` 等）
2. `.env` 文件中的凭证
3. Provider 专用认证（如 Copilot 通过 `gh auth`）
4. OAuth 凭证（`auth.json`）
5. `config.yaml` 中的自定义 endpoint 配置
6. Claude Code 凭证（仅当 Hermes 已显式配置时）

通过校验后，`cmd_chat()` 在后台启动更新检查和技能同步，然后调用 `cli_main()` 进入交互循环，最终实例化 `AIAgent`。

> **设计洞察 -- AIAgent 的 60+ 参数构造器**
>
> `AIAgent.__init__()` 接收超过 60 个参数，涵盖 API 连接（`base_url`、`api_key`、`provider`）、行为控制（`max_iterations`、`reasoning_config`）、回调系统（`tool_progress_callback`、`stream_delta_callback`）、会话管理（`session_id`、`session_db`）等。这种"大构造器"模式虽然不符合常规的 Clean Code 审美，但它将 Agent 的全部运行时依赖显式化，避免了隐式全局状态。每个 gateway 消息会创建全新的 `AIAgent` 实例，保证了请求级隔离。

---

## 关键配置文件

### config.yaml

位于 `{HERMES_HOME}/config.yaml`，是 Hermes 的主配置文件。`load_config()` 先深拷贝 `DEFAULT_CONFIG`，再用 `_deep_merge` 将用户配置覆盖上去：

```yaml
# 典型 config.yaml 结构
model: "anthropic/claude-sonnet-4"
toolsets:
  - hermes-cli
providers: {}
network:
  force_ipv4: false
agent:
  max_turns: 90
```

### .env

位于 `{HERMES_HOME}/.env`，存储 API Key 和敏感凭证。支持的 Key 包括各推理 Provider（OpenAI、Anthropic、OpenRouter）和各消息平台（Telegram、Discord、WeChat 等）。

### SOUL.md

位于 `{HERMES_HOME}/SOUL.md`，定义 Agent 身份和人格。由 `agent/prompt_builder.py` 中的 `load_soul_md()` 在构建 system prompt 时加载，占据 system prompt 的第一个 slot。若文件不存在，使用 `DEFAULT_SOUL_MD` 回退。

---

## HERMES_HOME 路径解析

`hermes_constants.py` 是整个项目的路径解析中枢，设计为零外部依赖（仅用 stdlib），可安全地从任何模块导入：

| 函数 | 用途 |
|------|------|
| `get_hermes_home()` | 返回 `HERMES_HOME` 或默认 `~/.hermes` |
| `get_default_hermes_root()` | Profile 模式下回溯到根目录，支持 Docker 部署 |
| `get_config_path()` | `{HERMES_HOME}/config.yaml` |
| `get_env_path()` | `{HERMES_HOME}/.env` |
| `get_hermes_dir(new, old)` | 向后兼容的子目录解析 |
| `get_subprocess_home()` | Docker 场景下的子进程 HOME 隔离 |

---

## 小结

Hermes 的启动流程可归纳为四个时序阶段：

1. **Profile 先行** -- 在所有模块 import 之前确定 `HERMES_HOME`
2. **环境初始化** -- .env 加载、日志配置、网络偏好
3. **命令路由** -- argparse 解析，无命令默认进入 chat
4. **Agent 构建** -- Provider 校验、技能同步、`AIAgent` 实例化

理解这条链路是后续深入各子系统（配置、工具、记忆、推理）的基础。

---

上一节 [0.1 架构全景](./01-architecture-landscape.md) | 下一节 [0.3 Agent 引擎概览](./03-agent-engine-overview.md) | 返回 [Chapter 0](./README.md)
