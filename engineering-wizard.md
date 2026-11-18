# wizard：交互操作向导

源文件：[skills/engineering/wizard/SKILL.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/wizard/SKILL.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 技能元数据

```yaml
name: wizard
description: 生成交互式 bash 向导，带用户完成只有人才能执行的步骤。用于开通基础设施、设置凭据或 CI 密钥、操作陌生第三方后台，或执行一次性迁移和切换。代理自己能完成的步骤不要使用本技能。
```

## 操作向导

**向导**是一个 bash 脚本，逐步引导人完成手动流程。这类流程每次手工做很烦，每次向 AI 重新解释也很烦。脚本打开 URL，准确说明点击和复制什么，接收输入，写入正确位置，例如 `.env` 和 GitHub secrets，每阶段确认并显示剩余阶段数。它可能配置第三方服务、执行一次性迁移，或将项目从一种状态切换到另一种。

[template.sh](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/wizard/template.sh) 已解决交互体验：阶段进度、确认关卡、跨平台打开 URL，包括 WSL、隐藏密钥输入、幂等更新 `.env`、写入 `gh secret` 或 `gh variable`、结束摘要。**你只需确定流程范围并编写各阶段。**`STAGES` 标记上方的库代码在每个向导中都相同，这种一致性正是目的，绝不手工修改。

默认向导是临时产物：为一次运行而建，放在临时目录或 `scripts/`，完成后删除。只有用户需要保存在仓库中的可重复配置流程时才提交。

### 流程

#### 1. 确定步骤与数据

列出用户必须手动执行的全部步骤和过程中收集的值。先读仓库，不要毫无准备地提问：

- 配置场景：读取 `.env`、`.env.example`、`.env.*`、`README`、`docker-compose*`、框架配置、`.github/workflows/*`。每个 `secrets.*` 或 `vars.*` 引用都是向导必须提供的值。
- 迁移或切换：了解当前状态、目标状态，以及之间不可逆的操作。

展示有序阶段及各阶段产出值，请用户确认，可增加、删除或重排。

**完成标准：**每阶段已按顺序命名，每个值都清楚：（a）用户从哪里获得；（b）写到哪里，`.env`、GitHub secret、两者，或无需保存，有些阶段只是操作；（c）是否为秘密值，需隐藏输入。

#### 2. 写清每阶段操作路径

明确用户应打开哪个 URL、在那里做什么、哪里显示所需值、填入哪个变量。例如“Dashboard → Developers → API keys → Reveal test key → 复制”。不知道当前界面或准确命令时，说明不确定，并询问用户或查文档，绝不编造可能不存在的步骤。

**完成标准：**每阶段都有陌生人也能照做的具体操作说明。

#### 3. 编写向导

复制 `template.sh` 到目标路径，将示例阶段替换为按依赖顺序排列的各个 `stage`。使用库辅助函数：`stage`、`say` 或 `step`、`open_url`、`ask` 或 `ask_secret`、`write_env`、`set_secret` 或 `set_var`、`pause` 或 `confirm`。`TOTAL_STAGES` 设为实际阶段数。

遵循模板标准：先打开 URL 再索取值；秘密值使用 `ask_secret`；所有需持久化的值用 `write_env`；只有 CI 真正需要的值才 `set_secret`；不可逆操作前 `confirm`。每个 `stage` 都会清屏，只显示当前阶段，因此每阶段聚焦一件事，别让用户需要的信息滚出屏幕。不要修改标记上方的库代码。

#### 4. 验证与交付

- 运行 `bash -n <script>`，有 `shellcheck` 时也运行。
- 运行 `chmod +x <script>`。
- 不要自己从头到尾执行，它会打开浏览器并等待人输入。改为静态追踪：步骤 1 的每个值都已收集并写到指定位置，每个 `set_secret` 名称都与 CI 的 `secrets.*` 引用完全相同。
- 告诉用户运行方法。如果是可重复的配置流程，将脚本提交并从 README 链接，让下一个人直接运行，而不是再问 AI。

---

返回：[技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
