# triage 配套资料：范围外请求知识库

源文件：[skills/engineering/triage/OUT-OF-SCOPE.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/triage/OUT-OF-SCOPE.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 范围外请求知识库

仓库的 `.out-of-scope/` 持久记录被拒绝的功能请求，用于：

1. **团队记忆**：保存拒绝原因，不让它随 Issue 关闭而丢失。
2. **去重**：新请求匹配旧拒绝决定时，直接指出原决定，避免重新争论。

### 目录结构

```
.out-of-scope/
├── dark-mode.md
├── plugin-system.md
└── graphql-api.md
```

每个**概念**一个文件，不是每个 Issue 一个。同一需求的多个请求归入同一个文件。

### 文件格式

用轻松可读的风格，更像短设计文档，不像数据库记录。通过段落、代码和示例让第一次接触的人也理解理由。

~~~~markdown
# 深色模式

项目不支持深色模式或面向用户的主题切换。

## Why this is out of scope

渲染流水线假设只有 ThemeConfig 定义的一套色板。多主题需要：

- 包裹整个组件树的主题上下文提供器。
- 各组件根据主题解析样式。
- 持久保存用户主题偏好的层。

这是明显的架构变化，不符合项目专注内容创作的定位。
主题应由嵌入或再分发输出的下游使用方处理。

```ts
// The current ThemeConfig interface is not designed for runtime switching:
interface ThemeConfig {
  colors: ColorPalette; // single palette, resolved at build time
  fonts: FontStack;
}
```

## Prior requests

- #42：“添加深色模式支持”
- #87：“为无障碍增加夜间主题”
- #134：“深色主题选项”
~~~~

#### 文件命名

使用简短可识别的 kebab-case 概念名，例如 `dark-mode.md`、`plugin-system.md`、`graphql-api.md`，让人不打开也能明白拒绝了什么。

#### 说明原因

提供实质理由，不是“我们不想做”，而是为什么。可依据：

- 项目范围或理念，例如项目专注 X，主题属于下游需求。
- 技术约束，例如支持它需要 Y，与 Z 架构冲突。
- 战略决定，例如为何选 A 而不是 B。

理由应长期有效。“现在太忙”等临时处境只是延期，不是真正拒绝。

### 何时检查目录

分诊步骤 1 收集上下文时读取全部文件。评估新 Issue 时：

- 检查请求是否匹配已有范围外概念。
- 按概念而不是关键词匹配，例如“夜间主题”匹配 `dark-mode.md`。
- 匹配时向维护者指出：“这与 `.out-of-scope/dark-mode.md` 相似。之前因某理由拒绝，您现在仍这样认为吗？”

维护者可能：

- **确认**：将新 Issue 追加到旧文件的 Prior requests，再关闭。
- **重新考虑**：删除或更新范围外文件，新 Issue 正常分诊。
- **不同意匹配**：两者相关但不同，继续正常分诊。

### 何时写入

仅在**增强请求**以 `wontfix` 被**拒绝**时，缺陷报告不写。增强 PR 同样适用，避免相同需求换成新代码再次提交。

因**已经实现**而关闭的 `wontfix` 不写入。它是已完成能力，不是拒绝，写入会让去重错误地认为功能被否决。关闭评论应指出现有实现位置。

流程：

1. 维护者决定请求不在范围内。
2. 检查是否已有匹配文件。
3. 有则追加到 Prior requests。
4. 没有则新建，写概念、决定、原因和首次请求。
5. 评论解释决定并提及知识库文件。
6. 添加 `wontfix` 标签并关闭。

### 更新或移除记录

维护者改变主意时，删除对应文件；无需重新打开旧 Issue，它们是历史记录。触发重新考虑的新 Issue 正常分诊。

---

返回：[所属技能主文](https://github.com/duo2530/mattpocock-skills/wiki/engineering-triage) · [技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
