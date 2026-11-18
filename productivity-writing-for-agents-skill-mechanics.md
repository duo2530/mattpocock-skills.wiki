# 代理写作配套资料：技能运行机制

源文件：[skills/productivity/writing-for-agents/SKILL-MECHANICS.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/productivity/writing-for-agents/SKILL-MECHANICS.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 技能运行机制

这是 [writing-for-agents](https://github.com/duo2530/mattpocock-skills/wiki/productivity-writing-for-agents) 中技能特有的部分，介绍元数据、调用选择和技能导航。其他写作原则都见 `SKILL.md`。

### 调用方式

两种选择，在两类负担之间权衡：

- **模型调用型**保留 `description`，代理可自主触发，其他技能也可调用。用户仍可手动输入名称；模型可调用始终包含用户可调用，描述只增加代理发现能力，不会剥夺人的入口。描述作为顶层上下文引用，始终加载，以永久上下文负担换取可发现性。纯参考型模型调用技能也适合容纳共享资料，供多个技能从同一处查阅。配置方式：省略 `disable-model-invocation`，面向模型编写含触发分支的描述，完整遵守主文的引用写作规则。
- **用户调用型**把描述移出代理可触达范围，只有人输入名称才能调用，其他技能也不能调用。上下文负担为零，但人需要记住它，付出认知负担。配置方式：设 `disable-model-invocation: true`；描述改为面向人的一句话概述，去掉触发清单。

只有代理必须自主使用，或其他技能必须调用时，才选模型调用型。始终手动触发的技能应设为用户调用型，不支付上下文负担。

两个用户调用型技能都需要的共享资料，不能放在其中一个技能里，因为它们无法相互触发。应移到技能系统之外的普通文件，供任何技能引用。

### 按调用方式拆分

如果有一个应独立触发的不同引导关键词，而且你确实在提示词里用它，或其他技能需要调用，就拆出模型调用型技能。新描述会始终占上下文，因此独立调用的价值必须值得这个开销。按流程顺序拆分的规则见主文。

### 技能导航

用户调用型技能多到记不住时，累计认知负担可通过一个**导航技能**缓解：它也是用户调用型，只列出其他技能及各自适用时机，让人只需记住一个入口。它只能提示，不能代为调用；用户调用型技能没有供代理触发的描述，只能由人调用。

---

返回：[所属技能主文](https://github.com/duo2530/mattpocock-skills/wiki/productivity-writing-for-agents) · [技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
