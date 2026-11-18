# domain-modeling：领域建模

源文件：[skills/engineering/domain-modeling/SKILL.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/domain-modeling/SKILL.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 技能元数据

```yaml
name: domain-modeling
description: 建立并完善项目的领域模型。讨论代码库术语、编写或修改 GLOSSARY.md，或记录与修改架构决策记录时使用。
```

## 领域建模

在设计过程中主动建立并完善项目的领域模型。这是一项需要**主动推进**的工作：质疑术语、构造边缘情况，并在概念明确时立刻记录术语表和决策。仅仅为了解用语而阅读 `GLOSSARY.md` 不属于本技能，任何技能都可以养成这一简单习惯。本技能适用于改变模型，而不是仅仅使用已有模型。

### 文件结构

大多数仓库只有一个领域上下文：

```
/
├── GLOSSARY.md
├── docs/
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```


如果根目录存在 `GLOSSARY-MAP.md`，说明仓库有多个上下文。该映射文件指明各上下文的位置：

```
/
├── GLOSSARY-MAP.md
├── docs/
│   └── adr/                          ← system-wide decisions
├── src/
│   ├── ordering/
│   │   ├── GLOSSARY.md
│   │   └── docs/adr/                 ← context-specific decisions
│   └── billing/
│       ├── GLOSSARY.md
│       └── docs/adr/
```


以上路径保持原样；`system-wide decisions` 表示整个系统的决策，`context-specific decisions` 表示特定上下文的决策。

按需创建文件：有内容可写时才创建。如果还没有 `GLOSSARY.md`，就在第一个术语明确时创建；如果还没有 `docs/adr/`，就在需要第一份架构决策记录时创建。

### 会话过程中

#### 对照术语表指出冲突

如果用户的用词与 `GLOSSARY.md` 中已有定义冲突，立即指出：“术语表将‘取消’定义为 X，但你现在似乎指 Y。究竟是哪一种？”

#### 让模糊用语变得准确

如果用户使用含糊或含义过多的词，提出一个精确的规范术语：“你说‘账户’，指的是 Customer 还是 User？它们是不同的概念。”

#### 讨论具体场景

讨论领域关系时，用具体场景检验它们。构造能触及边缘情况的场景，促使用户明确概念之间的边界。

#### 与代码交叉核对

用户说明某事如何运作时，检查代码是否一致。如有矛盾，明确指出：“代码会取消整个 Order，但你刚才说支持部分取消。哪个才是正确的？”

#### 随时更新 GLOSSARY.md

一个术语明确后，就当场更新 `GLOSSARY.md`。不要攒到最后一起处理，要在明确时立即记录。格式见 [GLOSSARY-FORMAT.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-domain-modeling-glossary-format)。

`GLOSSARY.md` 必须完全不包含实现细节。不要把它当作规格说明、草稿本或存放实现决策的地方。它只是术语表。

#### 谨慎建议创建架构决策记录

只有以下三点全部成立时，才建议创建 ADR：

1. **难以撤销**：日后改变主意需要付出明显代价。
2. **缺少背景就会让人困惑**：未来读者会想“为什么这样做？”
3. **确实经过权衡**：存在真正可行的其他方案，而你基于具体理由选择了其中一个。

缺少任何一点，就不写 ADR。格式见 [ADR-FORMAT.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-domain-modeling-adr-format)。

---

返回：[技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
