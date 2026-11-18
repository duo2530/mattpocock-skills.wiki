# handoff：会话交接

所属目录：`productivity` · 调用方式：用户调用 `/handoff`。

源文件：[skills/productivity/handoff/SKILL.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/productivity/handoff/SKILL.md)

固定源码版本：[`5863806dd4e15c63174bee4e7515a4256792ecfa`](https://github.com/duo2530/mattpocock-skills/commit/5863806dd4e15c63174bee4e7515a4256792ecfa)

## 技能元数据

```yaml
name: handoff
description: 将当前对话压缩整理为交接文档，供另一个代理接手。
argument-hint: "下一次会话将用于做什么？"
disable-model-invocation: true
```

## 完整译文

编写一份交接文档，总结当前对话，使一个没有当前会话上下文的代理能够继续这项工作。将文档保存到用户操作系统的临时目录中（优先使用 `$TMPDIR`，否则使用 `/tmp`；Windows 上使用 `%TEMP%`），不要保存在当前工作区中。

在文档中加入“建议使用的技能”一节，列明下一个代理应通过 Skill 工具调用哪些技能。

不要重复其他产物中已经记录的内容，例如规格说明、计划、架构决策记录（ADR）、Issue、提交和差异。改为通过路径或 URL 引用这些产物。

隐去所有敏感信息，例如 API 密钥、密码或个人身份信息。

如果用户传入了参数，将其视为对下一次会话重点的描述，并据此调整文档内容。

---

返回：[技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
