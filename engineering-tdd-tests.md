# tdd 配套资料：测试示例

源文件：[skills/engineering/tdd/tests.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/tdd/tests.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。代码示例（包括注释及测试名称）保留原文，便于直接对照源码。

## 好测试与坏测试

### 好测试

**集成测试风格**：通过真实接口进行测试，而不是对内部部件使用 Mock。

```typescript
// GOOD: Tests observable behavior
test("user can checkout with valid cart", async () => {
  const cart = createCart();
  cart.add(product);
  const result = await checkout(cart, paymentMethod);
  expect(result.status).toBe("confirmed");
});
```

特点：

- 测试用户或调用方关心的行为。
- 只使用公共 API。
- 能够经受内部重构。
- 描述做了什么，而不是如何实现。
- 每个测试只包含一个逻辑断言。

### 坏测试

**测试实现细节**：与内部结构耦合。

```typescript
// BAD: Tests implementation details
test("checkout calls paymentService.process", async () => {
  const mockPayment = jest.mock(paymentService);
  await checkout(cart, payment);
  expect(mockPayment.process).toHaveBeenCalledWith(cart.total);
});
```

警示信号：

- 对内部协作对象使用 Mock。
- 测试私有方法。
- 对调用次数或顺序进行断言。
- 行为没有改变，重构却导致测试失败。
- 测试名称描述如何实现，而不是做了什么。
- 通过接口以外的手段验证结果。

```typescript
// BAD: Bypasses interface to verify
test("createUser saves to database", async () => {
  await createUser({ name: "Alice" });
  const row = await db.query("SELECT * FROM users WHERE name = ?", ["Alice"]);
  expect(row).toBeDefined();
});

// GOOD: Verifies through interface
test("createUser makes user retrievable", async () => {
  const user = await createUser({ name: "Alice" });
  const retrieved = await getUser(user.id);
  expect(retrieved.name).toBe("Alice");
});
```

**照抄实现逻辑来计算期望值的测试**：期望值重复了实现逻辑，因此测试从构造上就会通过。

```typescript
// BAD: Expected value is recomputed the way the code computes it
test("calculateTotal sums line items", () => {
  const items = [{ price: 10 }, { price: 5 }];
  const expected = items.reduce((sum, i) => sum + i.price, 0);
  expect(calculateTotal(items)).toBe(expected);
});

// GOOD: Expected value is an independent, known literal
test("calculateTotal sums line items", () => {
  expect(calculateTotal([{ price: 10 }, { price: 5 }])).toBe(15);
});
```

---

返回：[tdd 技能主文](https://github.com/duo2530/mattpocock-skills/wiki/engineering-tdd) · [技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
