# 4.2 技能生命周期 -- Skill Lifecycle

> **定位**: 本节追踪一个 Skill 从磁盘文件到影响 Agent 行为的完整旅程。读完之后你会知道技能发现、索引构建、System Prompt 注入、Slash Command 调用以及捆绑同步的完整机制。

## 涉及的文件

| 文件 | 角色 |
|---|---|
| `agent/prompt_builder.py` | `build_skills_system_prompt()` -- 技能索引注入 System Prompt |
| `agent/skill_utils.py` | `iter_skill_index_files()` -- 文件系统遍历 |
| `agent/skill_commands.py` | `scan_skill_commands()` / `build_skill_invocation_message()` -- Slash Command |
| `tools/skills_tool.py` | `skills_list()` / `skill_view()` -- Agent 可调用的查询工具 |
| `tools/skills_sync.py` | `sync_bundled_skills()` -- 捆绑技能同步 |
| `tools/skills_hub.py` | Skills Hub 注册表适配器 -- 外部技能安装 |

---

## 生命周期总览

一个 Skill 从创建到被 Agent 使用，经历以下阶段：

```mermaid
flowchart LR
    A["磁盘文件<br/>~/.hermes/skills/"] --> B["发现<br/>iter_skill_index_files()"]
    B --> C["解析 + 过滤<br/>parse_frontmatter()<br/>platform / disabled / conditions"]
    C --> D["索引注入<br/>System Prompt<br/>build_skills_system_prompt()"]
    D --> E["Agent 感知<br/>名称+描述列表"]
    E --> F{"触发方式"}
    F -->|"用户 /slash-cmd"| G["Slash Command<br/>skill_commands.py"]
    F -->|"Agent 主动调用"| H["skill_view()<br/>skills_tool.py"]
    F -->|"会话预加载"| I["--skill 参数<br/>build_preloaded_skills_prompt()"]
    G --> J["完整指令注入<br/>对话上下文"]
    H --> J
    I --> J
```

---

## 阶段 1: 发现 -- 文件系统扫描

系统通过 `iter_skill_index_files()` 递归遍历所有技能目录：

```python
# file: agent/skill_utils.py:432-443
def iter_skill_index_files(skills_dir, filename):
    """Walk skills_dir yielding sorted paths matching filename.
    Excludes .git, .github, .hub directories.
    """
    matches = []
    for root, dirs, files in os.walk(skills_dir):
        dirs[:] = [d for d in dirs if d not in EXCLUDED_SKILL_DIRS]
        if filename in files:
            matches.append(Path(root) / filename)
    for path in sorted(matches, key=lambda p: str(p.relative_to(skills_dir))):
        yield path
```

扫描顺序固定：
1. **本地目录** `~/.hermes/skills/` 始终第一
2. **外部目录** `skills.external_dirs` 按配置顺序追加
3. 结果按相对路径排序，保证确定性

排除目录 `EXCLUDED_SKILL_DIRS = {".git", ".github", ".hub"}` 确保 Hub 管理数据不被当作 Skill 处理。

---

## 阶段 2: 解析与过滤

发现的每个 SKILL.md 经过多层过滤：

```
SKILL.md 文件
    |
    v
parse_frontmatter()               # 提取元数据
    |
    v
skill_matches_platform()          # 平台兼容？ (macos/linux/windows)
    |  No -> 跳过
    v
get_disabled_skill_names()         # 用户禁用？
    |  Yes -> 跳过
    v
_skill_should_show()               # 条件激活满足？
    |  No -> 跳过                   # (requires_toolsets, fallback_for_tools, ...)
    v
加入索引
```

`_find_all_skills()` 在 `tools/skills_tool.py:508-582` 实现了完整的扫描+过滤逻辑。它使用 `seen_names` 集合确保名称唯一性 -- 本地技能优先于同名外部技能。

---

## 阶段 3: 索引注入 System Prompt

`build_skills_system_prompt()` 是技能系统与 Agent 引擎的核心连接点。它构建一个紧凑的技能索引嵌入 System Prompt：

```python
# file: agent/prompt_builder.py:575-733
def build_skills_system_prompt(available_tools=None, available_toolsets=None):
    """Build a compact skill index for the system prompt.
    Two-layer cache:
      1. In-process LRU dict
      2. Disk snapshot (.skills_prompt_snapshot.json)
    Falls back to full filesystem scan when both miss.
    """
```

### 两层缓存架构

```mermaid
flowchart TD
    REQ["build_skills_system_prompt()"] --> L1{"Layer 1<br/>In-process LRU Cache<br/>_SKILLS_PROMPT_CACHE"}
    L1 -->|Hit| RET["返回缓存结果"]
    L1 -->|Miss| L2{"Layer 2<br/>Disk Snapshot<br/>.skills_prompt_snapshot.json"}
    L2 -->|Hit + manifest 匹配| BUILD["从 snapshot 构建索引"]
    L2 -->|Miss / 过期| SCAN["Full Filesystem Scan"]
    SCAN --> WRITE["写入 Disk Snapshot"]
    WRITE --> BUILD
    BUILD --> CACHE["写入 LRU Cache"]
    CACHE --> RET
```

**Layer 1 -- 进程内 LRU Cache**:
- 容量上限 `_SKILLS_PROMPT_CACHE_MAX = 8`（`prompt_builder.py:420`）
- Cache key 包含: skills_dir 路径、外部目录列表、可用工具集、平台标识
- 不同的工具集配置产生不同的缓存条目（Gateway 可能服务多平台）

**Layer 2 -- 磁盘快照**:
- 存储在 `~/.hermes/.skills_prompt_snapshot.json`
- 包含版本号、文件 manifest（mtime + size）、解析后的技能元数据
- 通过 manifest 比对实现失效检测：任何 SKILL.md 或 DESCRIPTION.md 的修改都会触发重建

```python
# file: agent/prompt_builder.py:441-451
def _build_skills_manifest(skills_dir):
    """Build an mtime/size manifest of all SKILL.md and DESCRIPTION.md files."""
    manifest = {}
    for filename in ("SKILL.md", "DESCRIPTION.md"):
        for path in iter_skill_index_files(skills_dir, filename):
            st = path.stat()
            manifest[str(path.relative_to(skills_dir))] = [st.st_mtime_ns, st.st_size]
    return manifest
```

> **设计洞察 -- 冷启动优化**: 全文件系统扫描（读取并解析 78 个 SKILL.md）在首次启动时可能耗时数百毫秒。磁盘快照使得后续启动只需比对 manifest（一次 stat 系统调用/文件）和读取一个 JSON 文件，将技能索引构建从 IO-bound 降为几乎即时。当 Agent 通过 `skill_manage` 创建或修改技能时，`clear_skills_system_prompt_cache(clear_snapshot=True)` 同时清除两层缓存。

### 索引格式

构建完成的索引是一个按类别分组的紧凑文本，直接嵌入 System Prompt：

```
## Available Skills

### research
- arxiv: Search and retrieve academic papers from arXiv...
- polymarket: Query prediction markets...

### mlops  
- axolotl: Fine-tune LLMs with Axolotl...
```

每个技能仅展示名称和截断描述（最长 60 字符，`extract_skill_description()` at `skill_utils.py:418-426`），最小化 token 消耗。

---

## 阶段 4: 触发 -- 三种调用方式

### 方式 A: Slash Command（用户主动调用）

用户输入 `/arxiv transformer attention` 时：

```python
# file: agent/skill_commands.py:200-262
def scan_skill_commands():
    """Scan skills dir, return mapping: "/command" -> skill info.
    Name normalization: spaces/underscores -> hyphens, strip non-alnum.
    """
    cmd_name = name.lower().replace(' ', '-').replace('_', '-')
    cmd_name = _SKILL_INVALID_CHARS.sub('', cmd_name)
    cmd_name = _SKILL_MULTI_HYPHEN.sub('-', cmd_name).strip('-')
    _skill_commands[f"/{cmd_name}"] = {
        "name": name,
        "description": description,
        "skill_md_path": str(skill_md),
        "skill_dir": str(skill_md.parent),
    }
```

调用时，`build_skill_invocation_message()` 构造一条包含完整技能指令的消息：

```python
# file: agent/skill_commands.py:291-326
def build_skill_invocation_message(cmd_key, user_instruction="", ...):
    activation_note = (
        f'[SYSTEM: The user has invoked the "{skill_name}" skill, '
        "indicating they want you to follow its instructions...]"
    )
    return _build_skill_message(loaded_skill, skill_dir, activation_note, ...)
```

消息结构：
```
[SYSTEM: The user has invoked the "arxiv" skill...]

---
name: arxiv
description: ...
---

# arXiv Research
(完整 SKILL.md 内容)

[This skill has supporting files you can load with the skill_view tool:]
- scripts/search.py

[Skill config (from ~/.hermes/config.yaml):
  wiki.path = /Users/xxx/wiki
]

The user has provided the following instruction: transformer attention
```

### 方式 B: Agent 主动调用（Tool Use）

Agent 看到 System Prompt 中的技能索引后，可以主动调用：

```
Agent: 用户要搜索论文，我看到 "arxiv" 技能可用。
       -> skill_view(name="arxiv")            # 加载完整指令
       -> skill_view(name="arxiv",            # 按需加载脚本
            file_path="scripts/search.py")
```

### 方式 C: 会话预加载（CLI --skill 参数）

```bash
hermes chat --skill arxiv --skill mlops/axolotl
```

```python
# file: agent/skill_commands.py:329-368
def build_preloaded_skills_prompt(skill_identifiers, ...):
    """Load skills for session-wide CLI preloading.
    Activation note: "...preloaded. Treat its instructions as active
    guidance for the duration of this session..."
    """
```

预加载的技能以更强的语气注入：它们被标记为"整个会话的主动指导"，而非一次性调用。

---

## 技能同步: 捆绑技能的生命周期管理

`tools/skills_sync.py` 管理仓库内置技能到用户目录的同步：

```
hermes-agent/skills/          (源: 仓库捆绑)
        |
        | sync_bundled_skills()
        v
~/.hermes/skills/             (目标: 用户目录)
        |
        | .bundled_manifest   (追踪文件)
```

### Manifest 机制

Manifest 文件 `~/.hermes/skills/.bundled_manifest` 以 `name:origin_hash` 格式记录每个同步过的技能：

```python
# file: tools/skills_sync.py:52-75
def _read_manifest():
    """Read manifest as {skill_name: origin_hash}.
    Handles v1 (plain names) and v2 (name:hash) formats.
    v1 entries get empty hash -> triggers migration.
    """
```

### 同步决策矩阵

| 状态 | manifest | 用户目录 | 捆绑目录 | 决策 |
|------|----------|---------|---------|------|
| 全新技能 | 无 | 无 | 有 | 复制到用户目录，记录 hash |
| 未修改 | hash 匹配 | 有 | 有更新 | 安全更新，记录新 hash |
| 用户已修改 | hash 不匹配 | 有 | 有更新 | **跳过** -- 尊重用户修改 |
| 用户已删除 | 有 | 无 | 有 | **不恢复** -- 尊重用户意愿 |
| 捆绑已移除 | 有 | 有/无 | 无 | 从 manifest 清除 |

> **设计洞察 -- 用户主权**: 同步机制以用户意愿为最高优先级。如果用户修改了某个技能（hash 不匹配），即使捆绑版本有更新也不会覆盖。如果用户删除了某个技能，即使下次更新也不会恢复。这种设计让用户可以放心地定制技能而不担心被覆盖。

---

## Skills Hub: 外部技能安装

`tools/skills_hub.py` 提供了从外部注册表安装技能的能力：

```python
# file: tools/skills_hub.py:62-85
@dataclass
class SkillMeta:
    name: str
    description: str
    source: str           # "official", "github", "clawhub", ...
    identifier: str       # e.g. "openai/skills/skill-creator"
    trust_level: str      # "builtin" | "trusted" | "community"

@dataclass
class SkillBundle:
    name: str
    files: Dict[str, Union[str, bytes]]   # relative_path -> content
    source: str
    trust_level: str
```

安装流程包含严格的安全检查：

```
                        Hub / GitHub
                            |
                            v
                    下载 SkillBundle
                            |
                            v
                    写入 .hub/quarantine/     # 隔离区
                            |
                            v
                    scan_skill()              # skills_guard.py 安全扫描
                            |
                    +-------+-------+
                    |               |
                 allowed         blocked
                    |               |
                    v               v
            移入 skills/        删除 + 报告
                    |
                    v
            记录 lock.json       # 溯源追踪
```

Hub 状态管理目录结构：

```
~/.hermes/skills/.hub/
  lock.json            # 已安装技能的溯源记录
  quarantine/          # 隔离区 -- 待扫描的技能
  audit.log            # 审计日志
  taps.json            # 已注册的技能源
  index-cache/         # 远程索引缓存（TTL: 1 小时）
```

---

## 完整数据流图

```mermaid
flowchart TD
    subgraph "启动时"
        SYNC["skills_sync.py<br/>捆绑同步"] --> DISK["~/.hermes/skills/<br/>78 个 SKILL.md"]
        HUB["skills_hub.py<br/>Hub 安装"] --> DISK
    end

    subgraph "System Prompt 构建"
        DISK --> SCAN["发现 + 解析 + 过滤"]
        SCAN --> SNAPSHOT["Disk Snapshot<br/>.skills_prompt_snapshot.json"]
        SCAN --> INDEX["技能索引<br/>name + description 列表"]
        INDEX --> SP["System Prompt"]
    end

    subgraph "运行时调用"
        SP --> AGENT["Agent 感知技能列表"]
        USER["/arxiv query"] --> SLASH["skill_commands.py"]
        AGENT -->|"主动调用"| SV["skill_view()"]
        SLASH --> INJECT["完整指令注入"]
        SV --> INJECT
        INJECT --> CTX["对话上下文"]
    end

    subgraph "自我改进"
        CTX -->|"经验沉淀"| SM["skill_manage()<br/>create / patch"]
        SM --> DISK
        SM -->|"清除缓存"| SNAPSHOT
    end
```

---

## 小结

技能生命周期的设计体现了几个核心原则：

1. **渐进式披露** -- 默认只暴露名称+描述，Agent 需要时再加载完整内容
2. **多层缓存** -- 进程内 LRU + 磁盘快照，最小化冷启动和热路径的开销
3. **用户主权** -- 同步机制尊重用户修改和删除，外部目录只读
4. **安全优先** -- Hub 安装必须经过隔离+扫描，即使 Agent 自创建的技能也不例外
5. **闭环反馈** -- skill_manage 创建/修改技能后清除缓存，下一轮 System Prompt 立即反映变化

---

## 导航

| 方向 | 链接 |
|------|------|
| 上一节 | [4.1 技能解剖](./41-skill-anatomy.md) |
| 下一节 | [4.3 自我改进闭环](./43-self-improvement-loop.md) |
