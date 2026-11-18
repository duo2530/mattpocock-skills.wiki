# tdd 配套资料：Mock 指南

源文件：[skills/engineering/tdd/mocking.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/tdd/mocking.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。代码示例（包括注释）保留原文，便于直接对照源码。Mock 指使用可控的模拟对象替代真实依赖。

## 何时使用 Mock

只在**系统边界**使用 Mock：

- 外部 API，例如支付、电子邮件等。
- 数据库（某些情况下；优先使用测试数据库）。
- 时间和随机性。
- 文件系统（某些情况下）。

不要对以下内容使用 Mock：

- 自己的类或模块。
- 内部协作对象。
- 任何由你控制的内容。

## 让设计便于使用 Mock

在系统边界上，设计易于使用 Mock 的接口：

**1. 使用依赖注入**

从外部传入依赖，而不是在内部创建：

```typescript
// Easy to mock
function processPayment(order, paymentClient) {
  return paymentClient.charge(order.total);
}

// Hard to mock
function processPayment(order) {
  const client = new StripeClient(process.env.STRIPE_KEY);
  return client.charge(order.total);
}
```

**2. 优先使用 SDK 风格的接口，而不是通用请求函数**

为每项外部操作创建专用函数，而不是用一个带条件逻辑的通用函数处理所有操作：

```typescript
// GOOD: Each function is independently mockable
const api = {
  getUser: (id) => fetch(`/users/${id}`),
  getOrders: (userId) => fetch(`/users/${userId}/orders`),
  createOrder: (data) => fetch('/orders', { method: 'POST', body: data }),
};

// BAD: Mocking requires conditional logic inside the mock
const api = {
  fetch: (endpoint, options) => fetch(endpoint, options),
};
```

采用 SDK 风格意味着：

- 每个 Mock 都返回一种特定的数据结构。
- 测试准备过程不需要条件逻辑。
- 更容易看出一个测试覆盖了哪些端点。
- 每个端点都有类型安全保障。

---

返回：[tdd 技能主文](https://github.com/duo2530/mattpocock-skills/wiki/engineering-tdd) · [技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
