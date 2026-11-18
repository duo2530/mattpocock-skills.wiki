# 项目配置模板：GitHub 问题跟踪

源文件：[skills/engineering/setup-matt-pocock-skills/issue-tracker-github.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/setup-matt-pocock-skills/issue-tracker-github.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 问题跟踪系统：GitHub

仓库的 Issue 和规格说明保存在 GitHub Issues。全部操作使用 `gh` CLI。

### 约定

- **创建 Issue**：`gh issue create --title "..." --body "..."`。多行正文使用 heredoc。
- **读取 Issue**：`gh issue view <number> --json number,title,body,labels,comments`。
- **列出 Issue**：`gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`，按需添加 `--label` 和 `--state` 筛选。
- **设为子 Issue**：使用 `gh issue create --parent <parent> ...`，或之后执行 `gh issue edit <parent> --add-sub-issue <child>`，要求 `gh` 2.94 及以上。旧版使用 `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`，数据库 ID 解释见下文。不支持子 Issue 时，在子项正文顶部写 `Part of #<parent>`。
- **阻塞关系**：使用 GitHub **原生 Issue 依赖**，这是规范且能在 UI 看到的表示方式。`gh` 2.94 及以上可用 `gh issue create --blocked-by <n>,<n> ...` 或 `gh issue edit <child> --add-blocked-by <blocker>`。旧版使用 `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`。这里的 ID 是阻塞项的数字**数据库 ID**，通过 `gh api repos/<owner>/<repo>/issues/<n> --jq .id` 获取，不是 `#number` 或 `node_id`。依赖功能不可用时，在子项正文顶部写 `Blocked by: #<n>, #<n>`。所有阻塞项关闭后才可开始。
- **统计未关闭的阻塞项**：`gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by`，只计算未关闭项，0 表示可开始。`gh issue view <n> --json blockedBy` 也会列出已关闭项，因此要用 `--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'` 筛选。
- **评论**：`gh issue comment <number> --body "..."`。
- **添加或移除标签**：`gh issue edit <number> --add-label "..."` 或 `--remove-label "..."`。
- **关闭**：先用 `gh issue comment <number> --body "..."` 发布说明，再 `gh issue close <number>`。对已关闭 Issue 使用 `gh issue close --comment` 会丢弃评论，却仍返回退出码 0。

通过 `git remote -v` 判断仓库；`gh` 在检出目录内运行时会自动判断。

只能向用户自己的仓库提交 Issue。除非用户拥有 `mattpocock/skills`，否则绝不向该技能来源仓库提交。fork 中的 `gh` 可能默认指向上游，因此每次会话第一次执行 `gh issue create` 前，用 `gh repo view --json nameWithOwner` 核对目标；如果不是用户的仓库，先与用户确认。

### 将拉取请求作为分诊入口

**PRs as a request surface: no.** 如果仓库把外部 PR 视为功能请求，将值改为 `yes`；`/triage` 会读取此开关。

启用后，PR 与 Issue 使用同样的标签和状态，改用对应 `gh pr` 命令：

- **读取 PR**：先 `gh pr view <number>`，再 `gh pr view <number> --comments`，并用 `gh pr diff <number>` 读取差异。非 TTY 下 `--comments` 只输出评论，不含正文。
- **列出待分诊的外部 PR**：`gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`。
- **评论、标签、关闭**：`gh pr comment`、`gh pr edit --add-label` 或 `--remove-label`、`gh pr close`。

GitHub 的 Issue 和 PR 共用编号，因此单独的 `#42` 可能是任一种。先用 `gh pr view 42` 判断，不成功再用 `gh issue view 42`。

### 技能要求“发布到问题跟踪系统”时

创建 GitHub Issue。

### 技能要求“获取相关任务单”时

按前面的“读取 Issue”操作。

### 探路操作

供 `/wayfinder` 使用。**地图**是一个 Issue，任务单是它的**子 Issue**。

- **地图**：使用 `wayfinder:map` 标签，正文包括 Notes、Decisions-so-far、Fog。创建命令 `gh issue create --label wayfinder:map`。
- **子任务单**：作为地图的 GitHub 子 Issue 关联，方法见前文。不支持子 Issue 时，在地图正文的任务列表添加子项，并在子项顶部写 `Part of #<map>`。标签为 `wayfinder:<type>`，类型为 `research`、`prototype`、`grilling` 或 `task`。领取后分配给实际推进的开发者。
- **阻塞关系**：见前文约定。
- **可领取任务查询**：用 `gh issue list --state open` 列出地图中未关闭的子项，范围以子 Issue 或任务列表为准。排除仍有未关闭阻塞项或已有负责人者；按地图顺序取第一个。阻塞可用前文统计命令，或检查 `Blocked by` 行。
- **领取**：`gh issue edit <n> --add-assignee @me`，这是本次会话的第一次写操作。
- **解决**：先 `gh issue comment <n> --body "<answer>"`，再 `gh issue close <n>`，然后向地图的 Decisions-so-far 追加结论摘要和链接。

---

返回：[所属技能主文](https://github.com/duo2530/mattpocock-skills/wiki/engineering-setup-matt-pocock-skills) · [技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
