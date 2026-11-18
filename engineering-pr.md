# pr：编写拉取请求正文

源文件：[skills/engineering/pr/SKILL.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/pr/SKILL.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 技能元数据

```yaml
name: pr
description: "编写 PR 正文时使用。"
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
```

使用以下模板编写 PR 正文。英文格式标签保留，便于保持原有 PR 格式：`Summary` 是变更概述，`Evidence` 是验证证据，`Merge Danger` 是合并风险，`Door` 表示操作可逆性，`Blast Radius` 表示影响范围。占位说明依次填写图示、差异草图或树；修改前后的截图、输出或测试；单向或双向门；可选说明；一个词的影响范围；可选后续影响。

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Evidence

- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>
```


### 各节写法

省略开场铺垫，文字简短。使用 `GLOSSARY.md` 的用户领域语言。

#### 变更概述

选择能讲清关键点的最小视图。

- 用伪代码表达逻辑或算法。以下示例表示保存时，内容未变则返回缓存，否则写入新内容并返回新结果：

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```


- 用调用树表达运行时控制流程：

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```


- 用组件树表达界面结构，包含重要状态和模块边界：

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```


- 用浅层文件树表达文件职责或大范围重构，下面依次是解析用户操作、持有会话状态、发送 API 请求：

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```


- 用 Mermaid 表达组件交互、控制流或数据流。示例为用户选择命令，界面发送展开后的提示词，后台进程流式返回结果：

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```


- 重点是已有结构中改了什么时，用 `diff`，并让差异形态匹配讨论主题。

组件修改：

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```


文件布局修改：

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```


调用树或调用栈修改：

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```


状态或控制流程修改：

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```


- 大部分内容都是新增、省略上下文会隐藏归属或顺序，或用户需要可复制的目标结构时，展示完整区块：

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```


##### 指导

每个可视化紧挨它支持的简短文字，只保留回答当前问题或解决当前讨论所需的调用、文件、属性、状态和边界。

可以用一种，也可以多种，通常不必全部使用。自行判断，不要让用户信息过载。

#### 验证证据

给出变更有效的具体证据，展示修改前后。

环境支持且修改可见时，截图是最优等级证据。

运行结果也是高质量证据，例如测试结果、控制台输出。用伪代码展示同一个具体测试如何先失败、后通过。

#### 合并风险

说明是单向门还是双向门。双向门可以退回，单向门不能。回滚便宜的 PR 风险较低；破坏性操作或难撤销的决定属于单向门。

影响范围指本 PR 可能带来的影响及波及范围。考虑所有可能，包括布局位移、使用方功能受损、移动端适配等。

署名来源见 [CREDITS.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-pr-credits)。

---

返回：[技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
