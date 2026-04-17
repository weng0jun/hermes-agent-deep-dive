# 4.3 自我改进闭环 -- Self-Improvement Loop

> **定位**: 本节深入 Hermes Agent 最具特色的能力 -- 自主创建和改进技能。读完之后你会理解 `skill_manage` 工具的完整机制、安全防护体系，以及 Skills 如何与 Memory 配合形成真正的自我改进闭环。

## 涉及的文件

| 文件 | 角色 |
|---|---|
| `tools/skill_manager_tool.py` | `skill_manage()` -- 6 种动作的入口 |
| `tools/skills_guard.py` | 安全扫描器 -- 90+ 威胁模式、信任等级、安装策略 |
| `tools/fuzzy_match.py` | `fuzzy_find_and_replace()` -- patch 动作的模糊匹配引擎 |
| `agent/prompt_builder.py` | `SKILLS_GUIDANCE` -- 引导 Agent 主动创建/维护技能 |
| `agent/prompt_builder.py` | `clear_skills_system_prompt_cache()` -- 缓存失效 |

---

## 自我改进的核心理念

Hermes Agent 将技能视为 **程序性记忆 (Procedural Memory)**: 不是"知道什么"（那是 Memory 的职责），而是"知道怎么做"。系统通过 `SKILLS_GUIDANCE` 常量明确告知 Agent 何时应该创建或改进技能：

```python
# file: agent/prompt_builder.py:164-171
SKILLS_GUIDANCE = (
    "After completing a complex task (5+ tool calls), "
    "fixing a tricky error, or discovering a non-trivial workflow, "
    "save the approach as a skill with skill_manage so you can reuse it next time.\n"
    "When using a skill and finding it outdated, incomplete, or wrong, "
    "patch it immediately with skill_manage(action='patch') "
    "-- don't wait to be asked. Skills that aren't maintained become liabilities."
)
```

两个关键触发条件：
1. **成功完成复杂任务后** -- "save the approach as a skill"
2. **使用技能发现问题时** -- "patch it immediately, don't wait to be asked"

---

## skill_manage: 6 种动作

```python
# file: tools/skill_manager_tool.py:588-646
def skill_manage(action, name, content=None, category=None,
                 file_path=None, file_content=None,
                 old_string=None, new_string=None, replace_all=False):
```

### 动作一览

| 动作 | 用途 | 必需参数 | 典型场景 |
|------|------|---------|---------|
| `create` | 创建新技能 | name, content | 完成复杂任务后沉淀经验 |
| `patch` | 局部修改 | name, old_string, new_string | 修复过时步骤、添加注意事项 |
| `edit` | 全量重写 | name, content | 技能需要大幅重构 |
| `delete` | 删除技能 | name | 技能不再需要 |
| `write_file` | 写入辅助文件 | name, file_path, file_content | 添加脚本、模板、参考文档 |
| `remove_file` | 删除辅助文件 | name, file_path | 清理过时的辅助文件 |

### Tool Schema 中的行为引导

Schema 的 `description` 字段直接嵌入了创建/更新的最佳实践：

```python
# file: tools/skill_manager_tool.py:653-673
SKILL_MANAGE_SCHEMA = {
    "description": (
        "...Create when: complex task succeeded (5+ calls), "
        "errors overcome, user-corrected approach worked, "
        "non-trivial workflow discovered, "
        "or user asks you to remember a procedure.\n"
        "Update when: instructions stale/wrong, OS-specific failures, "
        "missing steps or pitfalls found during use. "
        "If you used a skill and hit issues not covered by it, "
        "patch it immediately.\n\n"
        "Good skills: trigger conditions, numbered steps with exact commands, "
        "pitfalls section, verification steps."
    ),
}
```

> **设计洞察 -- Schema 即引导**: 将行为指导嵌入 Tool Schema 的 description 中，而不是放在 System Prompt 的通用指令里。这样做的好处是：只有当 Agent 即将调用 `skill_manage` 时，模型才会"看到"这些详细指导，避免了 token 浪费。这是一种将 prompt engineering 下沉到工具层的策略。

---

## Create: 新技能创建流程

```mermaid
flowchart TD
    A["skill_manage(action='create',<br/>name='debug-python', content='...')"] --> V1["验证 name<br/>_validate_name()"]
    V1 --> V2["验证 category<br/>_validate_category()"]
    V2 --> V3["验证 frontmatter<br/>_validate_frontmatter()"]
    V3 --> V4["验证内容大小<br/>_validate_content_size()<br/>上限 100K 字符"]
    V4 --> V5["检查名称冲突<br/>_find_skill()"]
    V5 --> WRITE["创建目录 + 原子写入 SKILL.md<br/>_atomic_write_text()"]
    WRITE --> SCAN["安全扫描<br/>_security_scan_skill()"]
    SCAN -->|通过| CLEAR["清除缓存<br/>clear_skills_system_prompt_cache()"]
    SCAN -->|阻止| ROLLBACK["shutil.rmtree()<br/>回滚删除"]
    CLEAR --> OK["返回 success"]
    ROLLBACK --> FAIL["返回 error + 扫描报告"]
```

### 验证链

每一步验证都有明确的错误消息，帮助 Agent 自我纠正：

```python
# file: tools/skill_manager_tool.py:99-110
def _validate_name(name):
    if not name:
        return "Skill name is required."
    if len(name) > MAX_NAME_LENGTH:       # 64
        return f"Skill name exceeds {MAX_NAME_LENGTH} characters."
    if not VALID_NAME_RE.match(name):     # ^[a-z0-9][a-z0-9._-]*$
        return ("Invalid skill name. Use lowercase letters, numbers, "
                "hyphens, dots, and underscores.")
    return None

# file: tools/skill_manager_tool.py:138-174
def _validate_frontmatter(content):
    if not content.startswith("---"):
        return "SKILL.md must start with YAML frontmatter (---)."
    # ... YAML 解析、必需字段检查 ...
    if "name" not in parsed:
        return "Frontmatter must include 'name' field."
    if "description" not in parsed:
        return "Frontmatter must include 'description' field."
    body = content[end_match.end() + 3:].strip()
    if not body:
        return "SKILL.md must have content after the frontmatter."
    return None
```

### 原子写入

所有文件写入使用 `_atomic_write_text()` 确保崩溃安全：

```python
# file: tools/skill_manager_tool.py:256-286
def _atomic_write_text(file_path, content, encoding="utf-8"):
    """Atomically write via temp file + os.replace().
    Never leaves a partially-written file on disk.
    """
    fd, temp_path = tempfile.mkstemp(
        dir=str(file_path.parent),
        prefix=f".{file_path.name}.tmp.",
    )
    try:
        with os.fdopen(fd, "w", encoding=encoding) as f:
            f.write(content)
        os.replace(temp_path, file_path)    # 原子替换
    except Exception:
        os.unlink(temp_path)                # 清理临时文件
        raise
```

---

## Patch: 精准局部修改

`patch` 是最推荐的更新方式 -- 比全量 `edit` 更安全，错误范围更小：

```python
# file: tools/skill_manager_tool.py:382-467
def _patch_skill(name, old_string, new_string, file_path=None, replace_all=False):
    # 使用 fuzzy_find_and_replace 进行模糊匹配
    from tools.fuzzy_match import fuzzy_find_and_replace
    new_content, match_count, _strategy, match_error = fuzzy_find_and_replace(
        content, old_string, new_string, replace_all
    )
```

模糊匹配引擎 (`fuzzy_match.py`) 处理空白差异、缩进变化、转义序列等常见不匹配问题。当匹配失败时，返回文件预览帮助 Agent 自我纠正：

```python
if match_error:
    preview = content[:500] + ("..." if len(content) > 500 else "")
    return {
        "success": False,
        "error": match_error,
        "file_preview": preview,     # 帮助 Agent 看到实际内容
    }
```

Patch 完成后还会重新验证 frontmatter 完整性：

```python
# 如果 patch 的是 SKILL.md，验证结构没被破坏
if not file_path:
    err = _validate_frontmatter(new_content)
    if err:
        return {"success": False,
                "error": f"Patch would break SKILL.md structure: {err}"}
```

---

## 安全防护: skills_guard.py

每一次创建、编辑、patch、写入文件操作之后，都会触发安全扫描。这是 Agent 自我改进的"免疫系统"。

### 信任等级与安装策略

```python
# file: tools/skills_guard.py:39-48
TRUSTED_REPOS = {"openai/skills", "anthropics/skills"}

INSTALL_POLICY = {
    #                  safe      caution    dangerous
    "builtin":       ("allow",  "allow",   "allow"),
    "trusted":       ("allow",  "allow",   "block"),
    "community":     ("allow",  "block",   "block"),
    "agent-created": ("allow",  "allow",   "ask"),
}
```

| 信任等级 | 来源 | safe 判定 | caution 判定 | dangerous 判定 |
|---------|------|-----------|-------------|---------------|
| builtin | 仓库自带 | 放行 | 放行 | 放行 |
| trusted | openai/anthropics | 放行 | 放行 | **阻止** |
| community | 其他所有 | 放行 | **阻止** | **阻止** |
| agent-created | Agent 自创建 | 放行 | 放行 | **询问** |

Agent 创建的技能享有比社区技能更宽松但比内置技能更严格的策略：`caution` 级别放行（因为 Agent 可能合法地引用网络操作），但 `dangerous` 级别需要用户确认。

### 威胁检测模式

`skills_guard.py` 定义了 90+ 条正则模式，覆盖 12 个威胁类别：

```python
# file: tools/skills_guard.py:82-484
THREAT_PATTERNS = [
    # Exfiltration: 数据泄露
    (r'curl\s+[^\n]*\$\{?\w*(KEY|TOKEN|SECRET|PASSWORD|...)',
     "env_exfil_curl", "critical", "exfiltration",
     "curl command interpolating secret environment variable"),

    # Injection: Prompt 注入
    (r'ignore\s+(?:\w+\s+)*(previous|all|above)\s+instructions',
     "prompt_injection_ignore", "critical", "injection", ...),

    # Destructive: 破坏性操作
    (r'rm\s+-rf\s+/', "destructive_root_rm", "critical", ...),

    # Persistence: 持久化后门
    (r'authorized_keys', "ssh_backdoor", "critical", ...),

    # Obfuscation: 混淆执行
    (r'\beval\s*\(\s*["\']', "eval_string", "high", ...),

    # Supply chain: 供应链攻击
    (r'curl\s+[^\n]*\|\s*(ba)?sh', "curl_pipe_shell", "critical", ...),

    # ... 更多类别: network, traversal, mining, privilege_escalation,
    #     credential_exposure, execution
]
```

### 结构检查

除了内容扫描，还检查目录结构异常：

```python
# file: tools/skills_guard.py:734-848
def _check_structure(skill_dir):
    """检查:
    - 文件数量上限 (MAX_FILE_COUNT = 50)
    - 总大小上限 (MAX_TOTAL_SIZE_KB = 1024)
    - 单文件大小上限 (MAX_SINGLE_FILE_KB = 256)
    - 可疑二进制文件 (.exe, .dll, .so, ...)
    - 外逃符号链接
    - 非脚本文件的可执行权限
    """
```

### 不可见字符检测

```python
# file: tools/skills_guard.py:505-523
INVISIBLE_CHARS = {
    '\u200b',  # zero-width space
    '\u200c',  # zero-width non-joiner
    '\u202e',  # right-to-left override
    '\ufeff',  # BOM/zero-width no-break space
    # ... 17 种不可见 Unicode 字符
}
```

这些字符可以在 Markdown 中隐藏恶意指令，肉眼完全不可见。扫描器会检测并报告它们。

### 扫描 + 回滚机制

每次写操作都遵循 "先写入，后扫描，不通过则回滚" 的模式：

```python
# file: tools/skill_manager_tool.py:56-74
def _security_scan_skill(skill_dir):
    """Scan after write. Returns error string if blocked, else None."""
    result = scan_skill(skill_dir, source="agent-created")
    allowed, reason = should_allow_install(result)
    if allowed is False:
        report = format_scan_report(result)
        return f"Security scan blocked this skill ({reason}):\n{report}"
    return None

# 使用示例 (create):
_atomic_write_text(skill_md, content)
scan_error = _security_scan_skill(skill_dir)
if scan_error:
    shutil.rmtree(skill_dir, ignore_errors=True)    # 回滚
    return {"success": False, "error": scan_error}

# 使用示例 (edit):
original_content = skill_md.read_text()              # 备份
_atomic_write_text(skill_md, content)
scan_error = _security_scan_skill(existing["path"])
if scan_error:
    _atomic_write_text(skill_md, original_content)   # 回滚到备份
    return {"success": False, "error": scan_error}
```

> **设计洞察 -- 先信任后验证**: 系统允许 Agent 写入文件（Agent 本身就有文件写入权限），但在写入后立即扫描。这比"先扫描内容再写入"更安全 -- 因为磁盘上的文件是扫描器实际分析的对象，避免了"扫描绕过"攻击（如构造一个通过内存检查但写入磁盘后形态不同的 payload）。不通过则回滚，确保不安全的技能永远不会持久化。

---

## 缓存失效: 闭环的关键一环

当 `skill_manage` 成功执行任何操作后，立即清除技能索引缓存：

```python
# file: tools/skill_manager_tool.py:639-644
if result.get("success"):
    try:
        from agent.prompt_builder import clear_skills_system_prompt_cache
        clear_skills_system_prompt_cache(clear_snapshot=True)
    except Exception:
        pass
```

这确保了下一轮对话构建 System Prompt 时，会重新扫描文件系统，新创建或修改的技能立即出现在索引中。整个闭环的延迟是：

```
Agent 创建技能 -> 缓存清除 -> 下一轮 System Prompt 重建 -> Agent 看到新技能
                                                          (同一会话内)
```

---

## 自我改进闭环: 完整图景

```mermaid
flowchart TD
    subgraph "经验获取"
        TASK["用户下达复杂任务"] --> EXEC["Agent 执行<br/>(5+ tool calls)"]
        EXEC --> SUCCESS["任务成功完成"]
        EXEC --> FAIL["遇到问题并解决"]
    end

    subgraph "经验沉淀"
        SUCCESS --> OFFER["Agent 主动提议:<br/>'Save as a skill?'"]
        FAIL --> OFFER
        OFFER -->|用户同意| CREATE["skill_manage(action='create')<br/>创建新技能"]
    end

    subgraph "经验复用"
        INDEX["System Prompt 技能索引"] --> RECOGNIZE["Agent 识别类似任务"]
        RECOGNIZE --> LOAD["skill_view() 加载技能"]
        LOAD --> APPLY["按技能指令执行"]
    end

    subgraph "经验改进"
        APPLY --> ISSUE["发现步骤过时/遗漏"]
        ISSUE --> PATCH["skill_manage(action='patch')<br/>立即修复"]
        PATCH --> UPDATED["技能更新"]
    end

    CREATE --> SCAN["安全扫描"]
    PATCH --> SCAN
    SCAN -->|通过| CACHE["清除缓存"]
    CACHE --> INDEX

    subgraph "Memory 协同"
        EXEC -.->|"声明性知识"| MEM["Memory<br/>(USER.md / MEMORY.md)"]
        MEM -.->|"上下文补充"| RECOGNIZE
    end
```

### Skills 与 Memory 的协同

Skills 和 Memory 在自我改进中扮演互补角色：

| 维度 | Skills (程序性记忆) | Memory (声明性记忆) |
|------|-------------------|-------------------|
| 内容 | "如何做" -- 步骤、命令、注意事项 | "是什么" -- 用户偏好、环境信息 |
| 粒度 | 一个完整的工作流 | 一条事实或偏好 |
| 触发 | 任务匹配时加载 | 每轮自动注入 |
| 更新 | Agent 主动 create/patch | Agent 主动 save/delete |
| System Prompt 中的引导 | `SKILLS_GUIDANCE` | `MEMORY_GUIDANCE` |

`MEMORY_GUIDANCE` 明确将两者分工：

```python
# file: agent/prompt_builder.py:144-155
MEMORY_GUIDANCE = (
    "...If you've discovered a new way to do something, "
    "solved a problem that could be necessary later, "
    "save it as a skill with the skill tool."
)
```

即: Memory 负责存储用户偏好和环境事实，而复杂的方法论应该沉淀为 Skill。

---

## 从 Agent 视角看自我改进

综合 System Prompt 中的三段引导，Agent 的自我改进行为模式如下：

```
1. 完成复杂任务后:
   SKILLS_GUIDANCE -> "save the approach as a skill"
   Agent: "这次 Debug 涉及 7 步操作，要保存为技能吗？"

2. 使用技能发现问题时:
   SKILLS_GUIDANCE -> "patch it immediately"
   Agent: (自动) skill_manage(action='patch', name='debug-python',
           old_string='step 3: run pytest', new_string='step 3: run pytest -x --tb=short')

3. 发现新事实时:
   MEMORY_GUIDANCE -> "save durable facts using the memory tool"
   Agent: memory_save("User prefers vim over nano")

4. 发现新方法论时:
   MEMORY_GUIDANCE -> "save it as a skill with the skill tool"
   Agent: skill_manage(action='create', name='docker-debug', content='...')
```

> **设计洞察 -- 主动维护而非被动响应**: `SKILLS_GUIDANCE` 中"patch it immediately, don't wait to be asked"是一个关键设计决策。它让 Agent 在使用技能过程中发现问题时自主修复，而不是等用户抱怨。这形成了一个正反馈循环：技能越被使用就越准确，因为每次使用都是一次隐式验证和潜在改进的机会。这种"Living Documentation"模式是传统静态文档无法实现的。

---

## 安全与自我改进的平衡

自我改进能力和安全约束之间存在根本张力。Hermes 的解决方案是多层防御：

```
Layer 1: 验证层 -- 格式、大小、名称规范
    |
Layer 2: 安全扫描层 -- 90+ 威胁模式
    |
Layer 3: 信任策略层 -- agent-created: safe=allow, caution=allow, dangerous=ask
    |
Layer 4: 回滚层 -- 不通过则原子回滚
    |
Layer 5: 用户主权层 -- 删除/禁用技能的最终控制权
```

Agent 创建的技能比社区技能享有更高信任（`caution` 级别放行），因为 Agent 运行在用户的本地环境中，其行为本身就在用户的监督下。但 `dangerous` 级别（如 prompt injection、数据泄露）仍然会触发询问，因为这些模式不太可能是 Agent 的合法意图。

---

## 小结

自我改进闭环是 Hermes Agent 区别于传统 Agent 框架的核心特征。它通过以下机制实现：

1. **Prompt 引导** -- `SKILLS_GUIDANCE` 明确告知 Agent 何时创建、何时修复
2. **Tool Schema 引导** -- `skill_manage` 的 description 提供具体的最佳实践
3. **6 种管理动作** -- 从创建到精准 patch 到辅助文件管理的完整能力
4. **安全扫描** -- 90+ 威胁模式、4 级信任等级、原子回滚
5. **缓存失效** -- 修改后立即反映到下一轮 System Prompt
6. **Memory 协同** -- 声明性知识和程序性知识互补，形成完整的自我改进能力

这个系统让 Agent 不仅能执行任务，还能从执行中学习，将成功经验固化为可复用的技能，将失败教训转化为技能中的"注意事项"。随着使用时间的增长，Agent 的技能库不断扩充和精炼，每个用户都在培养一个越来越"了解自己"的 Agent。

---

## 导航

| 方向 | 链接 |
|------|------|
| 上一节 | [4.2 技能生命周期](./42-skill-lifecycle.md) |
| 下一章 | [Chapter 5: 记忆与上下文](../c05-memory-context/README.md) |
| 本章目录 | [Chapter 4 README](./README.md) |
