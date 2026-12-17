---
name: orca-handoff
description: >-
  Generate a compact, self-contained handoff document for switching sessions,
  resetting a full context window, or handing over an Orca multi-agent
  orchestration (coordinator + workers + git worktrees) to a fresh agent
  session (Gemini, Claude Code, Codex, OpenCode, etc.). Use when the user says
  "handoff", "session handoff", "生成交接文档", "写个交接", "上下文快满了",
  "准备换会话", "换个 agent 接手", or asks to save current progress/worktree
  state for a new chat.
---

# Orca Session Handoff

将当前冗长的会话压缩为一份**高信噪比、自包含、适配 Orca 多 Agent 编排**的交接文档，让任意新会话（Gemini / Claude Code / Codex / OpenCode）以最少 Token 无缝接手。

## 执行步骤

### 1. 收集当前实时状态（只读，不改动代码）
在动笔前，快速确认当前工作区事实（避免凭记忆编造）：
- 当前项目路径、Git 分支、未提交改动概况（`git status -s`）。
- 如果本次会话涉及多 Agent / 多 Worktree，核对当前的 worktree 列表与各分支状态（`git worktree list` 或当前已知的 Orca worker 状态）。

### 2. 确定交接文档写入路径并自动防误提交
- **默认路径**：写入当前项目根目录的 `.orca-handoff.md`（若已存在则直接覆盖更新）。
- **自定义路径**：若用户指定了文件名（如 `HANDOFF.md` 或 `docs/HANDOFF.md`），按用户指定路径写入。
- **自动排除 Git 追踪（核心）**：交接文档属于个人临时会话文件，**严禁被 `git add` 或随代码提交**。
  - 若当前处于 Git 仓库中，生成交接文档时应确保该文件名已写入本仓库的本地私有排除文件（优先通过 `git rev-parse --git-path info/exclude` 获取 `.git/info/exclude`，避免修改团队共享的 `.gitignore` 产生额外 diff）；若尚未包含对应条目（如 `.orca-handoff.md`），则自动追加一行。
  - 若无法操作 `.git/info/exclude`（例如受限于权限），再考虑提示用户手动加入本地忽略或全局 `.gitignore`。
- 若当前不在任何项目目录内，写入临时目录 `/tmp/orca-handoff-YYYYMMDD-HHMM.md`。

### 3. 编写原则（严格遵守）
1. **极简防重复（省 Token）**：严禁粘贴大段源码或完整 Diff。用**文件路径、分支名、commit hash、已有文档路径、验证命令**代替代码搬运。
2. **事实与时效警告**：文首必须标注生成时间，并提醒下一任 Agent 在动手前先核实最新 `git status`、分支和仍在运行的 worker 状态。
3. **防止重复追问（Do Not Re-ask）**：明确写出已和用户拍板的方案、约束及已否决的选项，防止新会话推翻重来。
4. **记录死胡同（Dead Ends）**：写出已尝试但失败的思路或报错陷阱，避免新会话重复踩坑。
5. **敏感信息脱敏**：严禁写入任何 API Key、Token、密码、Cookie 或私密凭证。
6. **聚焦用户指令**：若用户在触发交接时指定了下一阶段的重点（例如“下个会话只做验收合并”），将其置顶突出。

---

## 交接文档模板

按以下精简结构写入文档（没有内容的章节可标注“无”或省略，禁止凑字数）：

```markdown
# Orca Session Handoff

> **生成时间**：YYYY-MM-DD HH:MM
> **项目路径**：`/absolute/path/to/repo`（当前分支：`<branch>`）
> **接手角色**：[主 Agent（架构师 & 验收人，不直接写业务代码） / 独立开发 Agent]
> **时效提示**：以下状态仅在生成时刻有效。动手前请先执行 `git status` / `git worktree list` 核实最新进展（尤其是仍在运行的 worker）。

## 1. 核心目标与下阶段重点
- **总体目标**：（1~2 句话说明最终交付物）
- **下一会话首要焦点**：（用户指定的重点，或当前最紧迫的一件事）

## 2. 已拍板的决策（Do Not Re-ask）
- [已确定的架构/技术选型/约束条件，及简短原因]
- [明确排除/拒绝的方案，避免重复讨论]

## 3. Orca Workers 与 Worktree 状态表
（若为单 Agent 会话可简化为“当前进度清单”）

| 任务模块 | 执行者 (Agent) | Worktree / 分支 | 文件边界 | 当前状态 | 验收命令 / 下一步 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 例：HID 协议层 | OpenCode | `feat/hid` | `crates/core/src/hid.rs` | ✅ 已过测待合并 | 检查 Diff 后合并回 `main` |
| 例：桌面 UI | Claude Code | `feat/ui` | `crates/ui/**` | 🔄 运行中 | 等待回报后审查 Diff |

## 4. 关键参考与改动索引
- 设计/方案文档：`docs/xxx.md`（直接引用路径，不复制正文）
- 关键文件/改动：`path/to/file` — 一句话说明改了什么或为何重要

## 5. 已踩过的坑 / 死胡同（Dead Ends）
- [试过但失败的做法 + 失败原因，防止新会话重踩]

## 6. 待决问题 / 需用户确认项
- [若有尚未敲定的边界问题列在这里；若无则写“无”]

## 7. 接手后的第一步与推荐 Skills
1. **第一步动作**：（给出明确、可直接执行的第一个检查或验证命令）
2. **验收标准**：（具体的构建/测试/运行验证命令）
3. **建议调用的 Skills**：（如 `orchestration`、`orca-cli`、`ego-browser` 等）
```

---

## 完成后的输出规范

写完交接文档后，不要把整篇文档再复述一遍，只需简短回复：
1. 给出交接文档的**文件链接/路径**，并确认已加入本地 Git 排除（`.git/info/exclude`），不会污染 `git status` 或误提交。
2. 如果有**仍在运行中的 Orca Workers**，提醒用户留意它们的分支状态。
3. 提供一段**可直接复制粘贴给新会话的极简启动提示词**：

```text
请先阅读 `<交接文档路径>`，核实当前 git/worktree 状态后，接手作为主 Agent 继续推进剩余任务与验收。
```
