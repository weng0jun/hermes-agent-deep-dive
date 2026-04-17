# Chapter 1: 启动与配置 -- Bootstrap & Configuration

> 从用户输入 `hermes` 到会话就绪，系统需要解析命令、加载配置、选择模型、初始化 Agent。这一章追踪这条启动链的每个环节。

## 本章结构

| 节 | 主题 | 核心问题 |
|---|------|---------|
| [1.1 CLI 入口与命令路由](./11-cli-entry.md) | CLI 入口、Profile 系统、子命令分发 | `hermes` 命令如何在 30+ 子命令和多 Profile 间路由？ |
| [1.2 配置系统](./12-config-system.md) | config.yaml 结构、.env 加载、Provider 配置 | 37 个顶层配置节如何分层加载并传递到 Agent？ |
| [1.3 Agent 初始化](./13-agent-init.md) | AIAgent.__init__() 参数、依赖注入、回调系统 | 55 个构造参数如何被 CLI/Gateway 两条路径注入？ |

## 前置知识

- [c00: 全局架构总览](../c00-project-overview/README.md)

## 关键数字

- `hermes_cli/main.py`: 6058 行，定义 30+ 子命令（109 个 `add_parser` 调用）
- `hermes_cli/config.py`: 3306 行，`DEFAULT_CONFIG` 含 37 个顶层配置节，版本号 17
- `run_agent.py`: 10829 行，`AIAgent.__init__()` 接受 55 个参数
- `hermes_cli/profiles.py`: 1094 行，完整的 Profile 生命周期管理
- `hermes_cli/runtime_provider.py`: 889 行，运行时 Provider 解析与凭证池
- `hermes_cli/callbacks.py`: 242 行，3 个 TUI 回调（clarify / secret / approval）

## 启动时序总览

```
用户输入 hermes chat -q "hello"
    |
    v
main.py 模块加载
    |--- _apply_profile_override()   # 预解析 -p/--profile，设置 HERMES_HOME
    |--- load_hermes_dotenv()        # 加载 ~/.hermes/.env + 项目 .env
    |--- setup_logging(mode="cli")   # 初始化文件日志
    |--- apply_ipv4_preference()     # 可选的 IPv4 强制
    |
    v
main() -> argparse 解析
    |--- 容器模式检测 (NixOS container routing)
    |--- 子命令分发 -> cmd_chat()
    |
    v
cmd_chat()
    |--- 首次运行检测 (_has_any_provider_configured)
    |--- prefetch_update_check()     # 后台版本检查
    |--- sync_skills(quiet=True)     # 同步 bundled skills
    |--- cli_main() -> _init_agent() -> AIAgent(55 个参数)
```

## 下一章

- [c02: Agent 核心引擎](../c02-agent-core/README.md) -- Agent 初始化之后的对话循环与工具调用
