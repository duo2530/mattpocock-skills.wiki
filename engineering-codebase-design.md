# codebase-design：代码库设计

源文件：[skills/engineering/codebase-design/SKILL.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/codebase-design/SKILL.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 技能元数据

```yaml
name: codebase-design
description: 设计深模块时使用的共同术语。当用户想设计或改进模块接口、寻找加深模块的机会、决定接缝位置、提升可测试性或便于 AI 浏览，或其他技能需要深模块术语时使用。
```

## 代码库设计

设计**深模块**：用一个小接口承载大量行为，将接口放在清晰的接缝上，并通过该接口测试。设计或重组代码时，使用这里的术语和原则。目标是让调用方学得少、用得多，让维护者能集中修改，也让所有人都容易测试。

### 术语表

准确使用以下术语，不要随意换成“组件”“服务”“API”或“边界”。保持用语一致正是本节的目的。

**模块（Module）**：任何具有接口和实现的事物。该定义刻意不限定规模，可以是函数、类、包，或跨越系统层次的功能切片。避免用 unit、component、service 替代。

**接口（Interface）**：调用方正确使用模块必须知道的一切，既包含类型签名，也包含不变量、调用顺序约束、出错方式、必要配置和性能特征。避免用 API 或 signature 替代，它们过于狭窄，只指类型层面的表面。

**实现（Implementation）**：模块内部的代码。它与**适配器**不同：适配器可以接口很小、实现很多，例如 Postgres 数据仓库；也可以接口很大、实现很少，例如内存假对象。讨论接缝时使用“适配器”，其余情况使用“实现”。

**深度（Depth）**：接口带来的能力收益。调用方或测试每学习一单位接口，能够使用多少行为。小接口背后承载大量行为时，模块很深；接口几乎和实现一样复杂时，模块很浅。

**接缝（Seam，Michael Feathers 提出）**：一个无需修改该位置代码就能改变行为的地方，即模块接口所在的位置。把接缝放在哪里，是独立于其背后放什么逻辑的设计决定。不要用 boundary 替代，因为它容易与领域驱动设计中的限界上下文混淆。

**适配器（Adapter）**：在某个接缝上满足接口的具体对象。这个词描述的是角色，即填补哪个位置，而不是内部包含什么。

**能力收益（Leverage）**：深度给调用方带来的好处。学习相同数量的接口，可以使用更多能力。一份实现能让 N 个调用位置和 M 个测试受益。

**局部性（Locality）**：深度给维护者带来的好处。修改、缺陷、知识和验证集中在一处，而不是分散到各调用方。修复一次，所有地方都得到修复。

### 深模块与浅模块

**深模块** = 小接口 + 大量实现：

```
┌─────────────────────┐
│   Small Interface   │  ← Few methods, simple params
├─────────────────────┤
│                     │
│  Deep Implementation│  ← Complex logic hidden
│                     │
└─────────────────────┘
```


图中表示方法少、参数简单，复杂逻辑隐藏在内部。

**浅模块** = 大接口 + 少量实现，应当避免：

```
┌─────────────────────────────────┐
│       Large Interface           │  ← Many methods, complex params
├─────────────────────────────────┤
│  Thin Implementation            │  ← Just passes through
└─────────────────────────────────┘
```


图中表示方法多、参数复杂，内部却只做转发。

设计接口时问自己：

- 能减少方法数量吗？
- 能简化参数吗？
- 能把更多复杂性隐藏到内部吗？

### 原则

- **深度是接口的属性，不是实现的属性。**深模块内部可以由小型、可 Mock、可替换的部件组成，只是这些部件不属于对外接口。模块既可以在实现内部拥有私有接缝，供自身测试使用，也可以在接口处拥有对外接缝。
- **删除检验。**设想删除模块：如果复杂性消失，它只是转发层；如果复杂性重新出现在 N 个调用方中，说明它确实有价值。
- **接口就是测试入口。**调用方和测试跨越同一个接缝。如果你想越过接口测试内部，模块的设计很可能不合适。
- **一个适配器意味着假想的接缝，两个适配器才意味着真实的接缝。**除非接缝两侧确实存在需要变化的东西，否则不要引入接缝。

### 为可测试性设计

好的接口让测试变得自然：

1. **接收依赖，不要自己创建。**

   ```typescript
   // Testable
   function processOrder(order, paymentGateway) {}

   // Hard to test
   function processOrder(order) {
     const gateway = new StripeGateway();
   }
   ```


2. **返回结果，不要制造副作用。**

   ```typescript
   // Testable
   function calculateDiscount(cart): Discount {}

   // Hard to test
   function applyDiscount(cart): void {
     cart.total -= discount;
   }
   ```


3. **缩小接口。**方法越少，需要的测试越少；参数越少，测试准备越简单。

### 关系

- 一个**模块**只有一个**接口**，即它展示给调用方和测试的表面。
- **深度**是模块的属性，相对于其接口衡量。
- **接缝**是模块接口所在的位置。
- **适配器**位于接缝处，并满足接口要求。
- **深度**为调用方带来**能力收益**，为维护者带来**局部性**。

### 不采用的理解方式

- **把深度定义为实现行数与接口行数之比**，即 Ousterhout 的定义：这会鼓励堆砌实现。这里用接口带来的能力收益衡量深度。
- **把接口仅理解为 TypeScript 的 `interface` 关键字或类的公共方法**：过于狭窄。此处接口包含调用方必须知道的每项事实。
- **使用 boundary**：容易与领域驱动设计的限界上下文混淆，应使用 seam 或 interface。

### 延伸阅读

- **根据依赖加深一组模块**，见 [DEEPENING.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-codebase-design-deepening)：依赖分类、接缝设计规则，以及用新测试替换旧测试而非层层叠加。
- **探索不同接口设计**，见 [DESIGN-IT-TWICE.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-codebase-design-design-it-twice)：并行启动子代理，设计多种截然不同的接口，再比较深度、局部性和接缝位置。

---

返回：[技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
