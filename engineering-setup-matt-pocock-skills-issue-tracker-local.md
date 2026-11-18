# 项目配置模板：本地 Markdown 问题跟踪

源文件：[skills/engineering/setup-matt-pocock-skills/issue-tracker-local.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/setup-matt-pocock-skills/issue-tracker-local.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 问题跟踪系统：本地 Markdown

仓库的 Issue 和规格说明保存为 `.scratch/` 中的 Markdown 文件。

### 约定

- 每个功能一个目录：`.scratch/<feature-slug>/`。
- 规格说明：`.scratch/<feature-slug>/spec.md`。
- 实现任务单各自独立成文件：`.scratch/<feature-slug>/issues/<NN>-<slug>.md`，从 `01` 开始编号，绝不合并为一份总任务文件。
- 在各 Issue 文件顶部附近用 `Status:` 行记录分诊状态，角色字符串见 `triage-labels.md`。
- 评论和对话历史追加在文件底部的 `## Comments` 标题下。

### 技能要求“发布到问题跟踪系统”时

在 `.scratch/<feature-slug>/` 下创建新文件，必要时先创建目录。

### 技能要求“获取相关任务单”时

读取引用路径中的文件。用户通常直接提供路径或 Issue 编号。

### 探路操作

供 `/wayfinder` 使用。**地图**是一份文件，每个**子任务单**也各有文件。

- **地图**：`.scratch/<effort>/map.md`，正文包括 Notes、Decisions-so-far、Fog，即笔记、目前决定和未知事项。
- **子任务单**：`.scratch/<effort>/issues/NN-<slug>.md`，从 `01` 编号，正文写问题。`Type:` 行记录 `research`、`prototype`、`grilling` 或 `task`；`Status:` 行记录 `claimed` 或 `resolved`。
- **阻塞关系**：顶部附近用 `Blocked by: NN, NN` 记录；所有列出的文件都为 `resolved` 时才解除阻塞。
- **可领取任务**：扫描 `.scratch/<effort>/issues/`，找出未完成、无阻塞、无人领取的任务，编号最小者优先。
- **领取**：开始工作前先将 `Status: claimed` 写入并保存。
- **解决**：在 `## Answer` 下追加答案，设为 `Status: resolved`，再向地图 `map.md` 的 Decisions-so-far 追加上下文引用，即结论摘要加链接。

---

返回：[所属技能主文](https://github.com/duo2530/mattpocock-skills/wiki/engineering-setup-matt-pocock-skills) · [技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
