# 效率技能目录

源文件：[skills/productivity/README.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/productivity/README.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 效率技能

不限于代码的通用工作流程工具。

### 用户调用

只能由用户手动输入名称调用。Claude Code 使用 `disable-model-invocation: true`；Codex 在 `agents/openai.yaml` 中使用 `policy.allow_implicit_invocation: false`。

- **[grill-me](https://github.com/duo2530/mattpocock-skills/wiki/productivity-grill-me)**：持续追问计划或设计，直到设计决策树的每个分支都明确。
- **[handoff](https://github.com/duo2530/mattpocock-skills/wiki/productivity-handoff)**：将当前对话整理为交接文档，让另一个代理继续。
- **[teach](https://github.com/duo2530/mattpocock-skills/wiki/productivity-teach)**：以当前目录保存学习状态，跨多个会话教授技能或概念。
- **[to-questionnaire](https://github.com/duo2530/mattpocock-skills/wiki/productivity-to-questionnaire)**：把无法独自决定的问题整理为 Markdown 问卷，交给掌握信息的人自行填写，或会议中一起填写。
- **[wait-what](https://github.com/duo2530/mattpocock-skills/wiki/productivity-wait-what)**：消息没讲明白时立即使用，让代理补上背景，采用术语表和直白英语重新解释。

### 模型调用

模型或用户都能调用，描述包含丰富触发条件，便于模型自主选择。

- **[grilling](https://github.com/duo2530/mattpocock-skills/wiki/productivity-grilling)**：围绕计划、决定或想法持续追问，直到设计树每个分支都明确。
- **[writing-for-agents](https://github.com/duo2530/mattpocock-skills/wiki/productivity-writing-for-agents)**：为代理编写技能、AGENTS.md、CLAUDE.md 和通过引用访问的文档。

---

返回：[技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
