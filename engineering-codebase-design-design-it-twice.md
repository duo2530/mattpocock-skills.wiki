# codebase-design 配套资料：多方案设计

源文件：[skills/engineering/codebase-design/DESIGN-IT-TWICE.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/codebase-design/DESIGN-IT-TWICE.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 多设计一次

用户希望为选中的模块加深方案探索其他接口时，采用以下并行子代理流程。它基于 Ousterhout 的“Design It Twice”：第一个想法往往不是最好的。

使用 [SKILL.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-codebase-design) 中的术语：模块、接口、接缝、适配器、能力收益。

### 流程

#### 1. 说明问题与约束

启动子代理前，先向用户说明选中方案的问题空间：

- 任何新接口都必须满足的约束。
- 它依赖哪些东西，以及依赖属于哪一类，见 [DEEPENING.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-codebase-design-deepening)。
- 用一段粗略示意代码让约束更具体。这不是方案提议，只用于解释约束。

展示后立即进入步骤 2。用户可以一边阅读思考，子代理一边并行工作。

#### 2. 启动子代理

并行启动至少 3 个子代理，各自使用全新上下文窗口。每个代理必须为加深后的模块设计一个**截然不同**的接口。

分别提供独立的技术说明，包含文件路径、耦合细节、[DEEPENING.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-codebase-design-deepening) 中的依赖类别，以及接缝背后的逻辑。技术说明独立于步骤 1 面向用户的问题说明。给每个代理不同的设计约束：

- 代理 1：“尽量缩小接口，目标最多 1 至 3 个入口。让每个入口提供尽可能多的能力。”
- 代理 2：“尽量提高灵活性，支持多种用例和扩展。”
- 代理 3：“针对最常见调用方优化，让默认场景极其简单。”
- 代理 4，如果适用：“围绕端口与适配器设计跨接缝依赖。”

说明中同时包含 [SKILL.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-codebase-design) 的架构术语和 `GLOSSARY.md` 的项目领域术语，确保各子代理命名一致。

每个子代理输出：

1. 接口：类型、方法、参数，以及不变量、调用顺序和出错方式。
2. 展示调用方如何使用的示例。
3. 接缝背后的实现隐藏了什么。
4. 依赖策略与适配器，见 [DEEPENING.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-codebase-design-deepening)。
5. 权衡：哪些地方能力收益高，哪些地方收益有限。

#### 3. 展示与比较

依次展示各方案，让用户逐个理解，然后用文字比较其**深度**，即接口带来的能力收益、**局部性**，即修改集中在哪里，以及**接缝位置**。

比较后给出自己的推荐：哪种设计最强，以及为什么。如果不同方案中的部分可以很好地结合，就建议混合方案。明确表达判断，用户需要有力的分析，而不只是一份菜单。

---

返回：[所属技能主文](https://github.com/duo2530/mattpocock-skills/wiki/engineering-codebase-design) · [技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
