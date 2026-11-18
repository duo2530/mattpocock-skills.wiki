# 项目配置模板：GitLab 问题跟踪

源文件：[skills/engineering/setup-matt-pocock-skills/issue-tracker-gitlab.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/setup-matt-pocock-skills/issue-tracker-gitlab.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 问题跟踪系统：GitLab

仓库的 Issue 和规格说明保存在 GitLab Issues。全部操作使用 [`glab`](https://gitlab.com/gitlab-org/cli) CLI。

### 约定

- **创建 Issue**：`glab issue create --title "..." --description "..."`。多行描述使用 heredoc；传入 `--description -` 可打开编辑器。
- **读取 Issue**：`glab issue view <number> --comments`，用 `-F json` 获取机器可读输出。
- **列出 Issue**：`glab issue list -O json`，按需添加 `--label` 筛选。
- **评论**：`glab issue note <number> --message "..."`。GitLab 把评论称为 note。
- **添加或移除标签**：`glab issue update <number> --label "..."` 或 `--unlabel "..."`。多个标签可用逗号分隔，也可重复参数。
- **关闭**：`glab issue close <number>` 不接受关闭评论，因此先用 `glab issue note <number> --message "..."` 发布说明，再关闭。
- **合并请求**：GitLab 将 PR 称为 merge request。使用 `glab mr create`、`glab mr view`、`glab mr note` 等，形式类似 `gh pr ...`，但以 `mr` 代替 `pr`，`note` 和 `--message` 代替 `comment` 和 `--body`。

通过 `git remote -v` 判断仓库；`glab` 在检出目录内运行时会自动判断。

### 将合并请求作为分诊入口

**MRs as a request surface: no.** 如果仓库把外部 MR 视为功能请求，将值改为 `yes`；`/triage` 会读取此开关。

启用后，MR 与 Issue 使用同样的标签和状态，改用 `glab mr` 命令：

- **读取 MR**：`glab mr view <number> --comments`，并用 `glab mr diff <number>` 读取差异。
- **列出待分诊的外部 MR**：`glab mr list -O json`，仅保留作者不是项目成员或所有者的 MR，即贡献者请求，而不是维护者正在推进的工作。
- **评论、标签、关闭**：`glab mr note`、`glab mr update --label` 或 `--unlabel`、`glab mr close`。

与 GitHub 不同，GitLab 的 Issue 和 MR 分别编号。因此只要知道维护者说的是哪一类，`#42` 就没有歧义。

### 技能要求“发布到问题跟踪系统”时

创建 GitLab Issue。

### 技能要求“获取相关任务单”时

运行 `glab issue view <number> --comments`。

### 探路操作

供 `/wayfinder` 使用。**地图**是一个 Issue，任务单是它的**子 Issue**。

- **地图**：使用 `wayfinder:map` 标签，正文包括 Notes、Decisions-so-far、Fog。创建命令 `glab issue create --label wayfinder:map`。支持原生 epic 的套餐也可用 epic 承载地图，但带标签的 Issue 适用于所有套餐。
- **子任务单**：描述顶部写 `Part of #<map>`，用 `glab issue create --linked-issues <map> --link-type relates_to` 关联地图，标签为 `wayfinder:<type>`，类型为 `research`、`prototype`、`grilling` 或 `task`。领取后分配给实际推进的开发者。
- **阻塞关系**：使用 GitLab **原生阻塞链接**，这是规范且能在 UI 看到的表示方式。将 `/blocked_by #<n>` 快捷操作作为评论发布：`glab issue note <child> --message "/blocked_by #<blocker>"`。该功能需要 Premium 或 Ultimate；免费套餐或不可用时，在描述顶部写 `Blocked by: #<n>, #<n>`。所有阻塞项关闭后才解除阻塞。
- **可领取任务查询**：用 `glab api projects/:id/issues/<map>/links` 列出地图子项，保留未关闭且带 `wayfinder:<type>` 标签的任务。排除仍有未关闭阻塞项或已有负责人者；阻塞关系可来自 `glab api projects/:id/issues/<child-iid>/links` 中原生 `blocked_by` 链接，或 `Blocked by` 行。按地图顺序取第一个。
- **领取**：`glab issue update <n> --assignee @me`，这是本次会话的第一次写操作。
- **解决**：先 `glab issue note <n> --message "<answer>"`，再 `glab issue close <n>`，然后向地图的 Decisions-so-far 追加结论摘要和链接。

---

返回：[所属技能主文](https://github.com/duo2530/mattpocock-skills/wiki/engineering-setup-matt-pocock-skills) · [技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
