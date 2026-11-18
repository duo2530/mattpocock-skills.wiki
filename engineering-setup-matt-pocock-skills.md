# setup-matt-pocock-skills：项目配置

源文件：[skills/engineering/setup-matt-pocock-skills/SKILL.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/setup-matt-pocock-skills/SKILL.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 技能元数据

```yaml
name: setup-matt-pocock-skills
description: "为仓库配置工程技能所需的问题跟踪系统、分诊标签和领域文档布局。首次使用其他工程技能前运行一次。"
disable-model-invocation: true
```


## 配置 Matt Pocock 的技能

建立工程技能所依赖的仓库级配置：

- **问题跟踪系统**：Issue 存放在哪里。默认 GitHub，也直接支持本地 Markdown。
- **分诊标签**：五种标准分诊角色实际使用的标签字符串。
- **领域文档**：`GLOSSARY.md` 和 ADR 的位置，以及阅读这些文件的规则。

这是由提示词引导的技能，不是确定性脚本。先探索，展示发现，与用户确认，然后再写入。

### 流程

#### 1. 探索

查看当前仓库，了解初始状态。读取实际存在的内容，不要猜测：

- `git remote -v` 和 `.git/config`：是否为 GitHub 仓库，具体是哪一个？
- 根目录的 `AGENTS.md` 和 `CLAUDE.md`：是否存在？是否已有 `## Agent skills` 章节？
- 根目录的 `GLOSSARY.md`、`GLOSSARY-MAP.md`，以及旧版 `CONTEXT.md`、`CONTEXT-MAP.md`。如果存在旧文件，建议用 `git mv` 改成 `GLOSSARY` 命名，并修改 `docs/agents/domain.md` 中相应名称。
- `docs/adr/` 和所有 `src/*/docs/adr/` 目录。
- `docs/agents/`：是否已有本技能上次生成的文件？
- `.scratch/`：可能说明已经采用本地 Markdown 问题跟踪约定。
- 是否安装了 `triage`：查看旁边是否有同名技能目录，或可用技能中是否有它。这决定是否执行 B 部分。
- monorepo 信号：`pnpm-workspace.yaml`、`package.json` 的 `workspaces` 字段，或已有内容且各自含 `src/` 的 `packages/*`。真正大型的多包仓库才有这些信号；没有时按单上下文处理，绝大多数仓库都如此。

#### 2. 展示发现并询问

概括现有与缺失内容，依次处理各部分。每次只讨论一部分，收到答案再进入下一部分。

先给推荐答案，让用户一个词就能接受。只有选择确实产生分支时才补一句解释。探索已确定可跳过的部分直接略过，例如未安装 `triage` 时跳过 B，没有 monorepo 时跳过 C。

**A：问题跟踪系统。**

> 说明：它决定仓库的 Issue 存在哪里。`to-tickets`、`triage`、`to-spec` 等技能会读写它，需要知道应该调用 `gh issue create`、向 `.scratch/` 写 Markdown，还是遵循你描述的其他流程。请选择真正用于跟踪本仓库工作的地方。

这些技能原本面向 GitHub。远程指向 GitHub 时推荐 GitHub；指向 GitLab，无论官方或自托管时推荐 GitLab。否则，或用户有其他偏好时，提供：

- **GitHub**：使用仓库的 GitHub Issues，通过 `gh` CLI 操作。
- **GitLab**：使用仓库的 GitLab Issues，通过 [`glab`](https://gitlab.com/gitlab-org/cli) CLI 操作。
- **本地 Markdown**：Issue 保存为 `.scratch/<feature>/` 下的文件，适合个人项目或没有远程仓库的项目。
- **其他**：例如 Jira、Linear，请用户用一段话说明流程，按自由文本记录。

将选择写入 `docs/agents/issue-tracker.md`。GitHub 和 GitLab 模板都有“是否把 PR 当作需求入口”的开关，默认**关闭**。保持关闭，不主动询问；希望将外部 PR 纳入分诊队列的用户可以日后自行修改。

GitHub 或 GitLab 必须有可访问的仓库。用户选择后，如果没有远程指向对应平台，就向用户索取 URL 并配置，必要时 `git init`，再 `git remote add origin <url>`，然后才继续。从当前目录运行 `gh repo view` 或 `glab repo view` 能显示项目才算完成；失败时停止，告诉用户缺少什么。

**B：分诊标签用语。**未安装 `triage` 时完全跳过，不为未安装的技能配置标签。

已安装时，只问一个问题：

> 保留默认分诊标签吗？推荐：**是**。

默认五种角色与标签同名：`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`。用户同意时原样写入。只有用户拒绝时，通常是现有系统已有其他叫法，例如用 `bug:triage` 表示 `needs-triage`，才收集覆盖值，让 `triage` 复用现有标签而不重复创建。

**C：领域文档。**默认采用**单上下文**：根目录一份 `GLOSSARY.md` 加 `docs/adr/`。它适合几乎所有仓库，直接写入，无需提问。

只有探索发现 monorepo 信号时，才提供**多上下文**布局：根目录 `GLOSSARY-MAP.md` 指向各上下文的 `GLOSSARY.md`。此时确认用户选择哪种布局。

#### 3. 确认并修改

向用户展示以下草稿：

- 将加入 `CLAUDE.md` 或 `AGENTS.md` 的 `## Agent skills` 区块，文件选择规则见步骤 4。
- `docs/agents/issue-tracker.md`、`docs/agents/domain.md`，以及仅在安装 `triage` 时生成的 `docs/agents/triage-labels.md`。

写入前让用户有机会修改。

#### 4. 写入

**选择要修改的文件：**

- 有 `CLAUDE.md` 就改它。
- 否则，有 `AGENTS.md` 就改它。
- 两者都没有时，询问用户创建哪个，不要替用户决定。

已有 `CLAUDE.md` 时绝不要另建 `AGENTS.md`，反之亦然，始终修改已有文件。

所选文件已有 `## Agent skills` 时，就地更新，不追加重复区块，也不要覆盖周围章节的用户修改。

区块模板如下，保留英文标题供其他技能识别：

```markdown
## Agent skills

### Issue tracker

[用一句话概括问题存在哪里]。参见 `docs/agents/issue-tracker.md`。

### Triage labels

[用一句话概括标签用语]。参见 `docs/agents/triage-labels.md`。

### Domain docs

[用一句话说明采用 single-context 还是 multi-context 布局]。参见 `docs/agents/domain.md`。
```

只有已安装 `triage` 且执行了 B 部分时，才包含 `### Triage labels` 子区块，并生成对应文档；否则两者都省略。

如果在 GitHub 或 GitLab 上执行了 B 部分，创建所有已配置但尚不存在的标签，使用 `gh label create` 或 `glab label create`。

然后以本技能目录中的种子模板为起点，写入文档：

- [issue-tracker-github.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-setup-matt-pocock-skills-issue-tracker-github)：GitHub。
- [issue-tracker-gitlab.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-setup-matt-pocock-skills-issue-tracker-gitlab)：GitLab。
- [issue-tracker-local.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-setup-matt-pocock-skills-issue-tracker-local)：本地 Markdown。
- [triage-labels.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-setup-matt-pocock-skills-triage-labels)：标签映射，仅限已安装 `triage`。
- [domain.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-setup-matt-pocock-skills-domain)：领域文档阅读规则和布局。

选择其他跟踪系统时，根据用户描述从头编写 `docs/agents/issue-tracker.md`。

#### 5. 完成

告诉用户配置完成，以及哪些工程技能现在会读取这些文件。说明以后可以直接编辑 `docs/agents/*.md`；只有切换跟踪系统或想重新开始时才需重跑本技能。

---

返回：[技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
