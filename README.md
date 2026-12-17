# orca-handoff

一个面向 **Orca 多 Agent 编排（Coordinator + Workers + Git Worktrees）** 与日常跨会话切换的全局 Agent Skill。

当你主 Agent 的上下文快满、准备重置会话，或想无缝切换到另一个 Agent（如 Gemini / Claude Code / Codex / OpenCode）接手时，一键生成高信噪比、自包含的 `.orca-handoff.md` 交接文档。

## 核心特性

- **极简防重复（省 Token）**：严禁粘贴大段源码或 Diff，改用文件路径、分支名、设计文档路径与验证命令索引。
- **Orca 多 Agent 状态快照**：内置 Worktree / 分支、执行 Agent、文件边界与验收状态表，换会话不丢进度。
- **防重复追问与防踩坑**：明确沉淀已拍板决策（Do Not Re-ask）与已验证失败的死胡同（Dead Ends）。
- **时效警告与敏感脱敏**：提醒新会话动手前核实最新 Git / Worktree 状态，并自动过滤 API Key / Token 等敏感信息。
- **自动防误提交（零污染 Git）**：优先将 `.orca-handoff.md` 写入本地私有的 `.git/info/exclude`（不改动团队共享的 `.gitignore`），确保个人交接文档不会随代码提交。
- **一键接棒提示词**：生成交接文档后直接输出可直接粘贴给新会话的启动词。

## 安装方式

使用开放 Agent Skills CLI 全局安装：

```bash
npx skills add songni370/orca-handoff -g
```

## 使用方式

在任意支持 Agent Skills 的会话（Gemini / Antigravity / Claude Code / Codex / OpenCode）中，直接说：

- `生成交接文档`
- `上下文快满了，写个交接`
- `准备换会话，用 orca-handoff`

执行后会在当前项目根目录生成 `.orca-handoff.md`，新开一个会话粘贴它给出的接棒提示词即可无缝继续。
