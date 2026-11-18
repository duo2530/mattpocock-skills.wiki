# implement：实现任务

源文件：[skills/engineering/implement/SKILL.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/implement/SKILL.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 技能元数据

```yaml
name: implement
description: "根据规格说明或一组任务单实现工作。"
disable-model-invocation: true
```

实现用户在规格说明或任务单中描述的工作。

如果用户提供了任务单引用，先从问题跟踪系统获取任务单，并在开始前说明其标题。如果引用不明确，向用户询问。

尽可能通过 Skill 工具调用 `tdd`，在事先约定的测试边界上开展测试。

经常运行类型检查和单个测试文件；结束时运行一次完整测试套件。

完成后，通过 Skill 工具调用 `code-review` 审查工作。

将工作提交到当前分支。

---

返回：[技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
