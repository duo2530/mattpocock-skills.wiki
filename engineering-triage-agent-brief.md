# triage 配套资料：代理任务说明

源文件：[skills/engineering/triage/AGENT-BRIEF.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/triage/AGENT-BRIEF.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 编写代理任务说明

代理任务说明是在 GitHub Issue 或 PR 进入 `ready-for-agent` 时发布的结构化评论，是无人值守代理开展工作的权威规格。原始正文和讨论提供背景，任务说明才是执行契约。

说明代理**应该做什么**：Issue 通常从头实现变更；PR 则针对现有差异继续完成、补齐缺口或处理审查意见。原则相同，下方 PR 示例展示区别。

### 原则

#### 长期有效比定位精确更重要

任务可能等待数天或数周，期间代码会变化。说明应在文件重命名、迁移、重构后仍有用：

- 描述接口、类型和行为契约。
- 指出应寻找或修改的具体类型、函数签名或配置结构。
- 不引用文件路径或行号，它们会过时。
- 不假定当前实现结构会保持不变。

#### 描述行为，而不是操作步骤

说明系统应该做什么，代理会重新探索并自行决定实现方式。

- 好：“`SkillConfig` 接受类型为 `CronExpression` 的可选 `schedule` 字段。”
- 不好：“打开 src/types/skill.ts，在第 42 行加 schedule。”
- 好：“用户无参数运行 `/triage` 时，看到需要关注的 Issue 摘要。”
- 不好：“在主处理函数添加 switch。”

#### 完整验收标准

每份说明都必须有具体、可测试、可独立验证的验收标准，让代理知道何时完成。

- 好：“`gh issue list --label needs-triage` 返回已完成初步分类的 Issue。”
- 不好：“分诊应该正常工作。”

#### 明确范围边界

写清不包含什么，避免过度打磨或自行扩展相邻功能。

### 模板

以下模板和示例保留英文结构标题及字段名，便于流程识别；内容说明已译成中文。

```markdown
## Agent Brief

**Category:** bug / enhancement
**Summary:** 用一句话描述需要做什么。

**Current behavior:**
当前发生什么。缺陷写错误行为，增强写功能将基于的现状。

**Desired behavior:**
完成后应该怎样，明确边缘情况和出错条件。

**Key interfaces:**
- `TypeName`：需要改什么，为什么。
- `functionName()` 返回类型：现在返回什么，应改为什么。
- 配置结构：需要哪些新选项。

**Acceptance criteria:**
- [ ] 具体、可测试的标准 1
- [ ] 具体、可测试的标准 2
- [ ] 具体、可测试的标准 3

**Out of scope:**
- 本 Issue 不应修改或处理的事情。
- 看似相关但应独立处理的相邻功能。
```

### 示例

#### 好的缺陷任务说明

```markdown
## Agent Brief

**Category:** bug
**Summary:** 技能描述截断在单词中间，造成不完整输出。

**Current behavior:**
技能描述超过 1024 字符时，直接在第 1024 字符截断，不考虑单词边界，
因此可能以半个词结束，例如“Use when the user wants to confi”。

**Desired behavior:**
在 1024 字符之前的最后一个单词边界截断，并追加“...”表示省略。

**Key interfaces:**
- `SkillMetadata` 的 `description` 字段无需改类型，
  但填入该字段的验证或处理逻辑需考虑单词边界。
- 所有读取 SKILL.md 元数据并提取 description 的函数。

**Acceptance criteria:**
- [ ] 少于 1024 字符的描述不变。
- [ ] 超过 1024 字符时，在 1024 之前最后一个单词边界截断。
- [ ] 截断后以“...”结束。
- [ ] 包含“...”在内的总长度不超过 1024 字符。

**Out of scope:**
- 修改 1024 字符上限。
- 支持多行描述。
```

#### 好的增强任务说明

```markdown
## Agent Brief

**Category:** enhancement
**Summary:** 支持 `.out-of-scope/` 目录，记录被拒绝的功能请求。

**Current behavior:**
拒绝功能时，以 wontfix 标签和评论关闭 Issue，没有持久记录决定和原因。
后续类似请求需要维护者回忆或搜索旧讨论。

**Desired behavior:**
将被拒绝请求记录在 `.out-of-scope/<concept>.md`，
保存决定、原因、所有相关请求链接。分诊新 Issue 时检查是否匹配。

**Key interfaces:**
- 目录中的 Markdown 文件应含 `# Concept Name` 标题、
  `**Decision:**`、`**Reason:**`，以及 `**Prior requests:**` 链接列表。
- 分诊早期读取全部 `.out-of-scope/*.md`，按概念相似性匹配请求。

**Acceptance criteria:**
- [ ] 以 wontfix 拒绝功能时创建或更新目录中的记录。
- [ ] 文件含决定、原因和已关闭 Issue 的链接。
- [ ] 已有匹配文件时追加到 Prior requests，不新建重复文件。
- [ ] 分诊时检查已有记录，遇到匹配的旧拒绝决定时向维护者指出。

**Out of scope:**
- 自动匹配，匹配由人确认。
- 重新开放被拒绝的功能。
- 缺陷报告，该目录只记录被拒绝的增强请求。
```

#### 好的 PR 任务说明

对于 PR，“当前行为”描述差异的现状，任务是继续完成或修复，而不是从头开发。

```markdown
## Agent Brief

**Category:** enhancement
**Summary:** 完成贡献者为 triage list 添加的 --json 输出参数。

**Current behavior:**
PR 已添加 --json，将 Issue 列表序列化为 JSON。
正常流程可用，符合命令结构，但错误仍以普通文本输出，且新参数没有测试。

**Desired behavior:**
使用 --json 时，包括错误在内的全部输出都以合法 JSON 写到 stdout，退出码不变。
不传参数时保持现有人类可读输出不变。

**Key interfaces:**
- --json 下错误路径输出 `{ "error": string }`，而非纯文本。
- 复用 PR 已增加的序列化器，不另建第二个。

**Acceptance criteria:**
- [ ] triage list --json 在成功和错误时均输出合法 JSON。
- [ ] 退出码与非 JSON 命令相同。
- [ ] 测试覆盖 --json 成功输出及一个错误场景。
- [ ] 默认非 JSON 输出逐字节不变。

**Out of scope:**
- 给其他命令添加 --json。
- 修改 PR 已定义的成功载荷结构。
```

#### 不好的任务说明

```markdown
## Agent Brief

**Summary:** 修复分诊缺陷。

**What to do:**
分诊那个东西坏了，看看主文件然后修好。
150 行附近的函数有问题。

**Files to change:**
- src/triage/handler.ts（第 150 行）
- src/types.ts（第 42 行）
```

问题在于：没有分类；“那个东西坏了”很模糊；路径和行号会过时；没有验收标准；没有范围边界；没有说明现状与目标行为。

---

返回：[所属技能主文](https://github.com/duo2530/mattpocock-skills/wiki/engineering-triage) · [技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
