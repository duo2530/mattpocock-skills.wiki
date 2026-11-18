# domain-modeling 配套资料：领域术语表格式

源文件：[skills/engineering/domain-modeling/GLOSSARY-FORMAT.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/domain-modeling/GLOSSARY-FORMAT.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## GLOSSARY.md 格式

### 结构

```md
# {上下文名称}

{用一两句话说明该上下文是什么，以及为什么存在。}

## 领域用语

**Order**：
{用一两句话定义该术语。}
_避免使用_：Purchase、transaction

**Invoice**：
交付后发送给客户的付款请求。
_避免使用_：Bill、payment request

**Customer**：
下订单的个人或组织。
_避免使用_：Client、buyer、account
```

### 规则

- **作出明确选择。**同一个概念有多个叫法时，选出最合适的一个，把其他叫法放在“避免使用”下面。
- **定义要简短。**最多一两句话。定义它是什么，而不是描述它做什么。
- **只包含本项目上下文特有的术语。**超时、错误类型、工具模式等通用编程概念不应收录，即使项目大量使用它们。添加前先问：这是此上下文特有的概念，还是通用编程概念？只收录前者。
- **出现自然分组时使用小标题。**如果所有术语都属于同一个紧密相关的领域，平铺列表即可。

### 单上下文与多上下文仓库

**单上下文，大多数仓库属于这种情况：**根目录只有一份 `GLOSSARY.md`。

**多上下文：**根目录的 `GLOSSARY-MAP.md` 列出各上下文、所在位置及相互关系：

```md
# 术语表映射

## 上下文

- [Ordering](./src/ordering/GLOSSARY.md)：接收并跟踪客户订单。
- [Billing](./src/billing/GLOSSARY.md)：生成发票并处理付款。
- [Fulfillment](./src/fulfillment/GLOSSARY.md)：管理仓库拣货与发货。

## 关系

- **Ordering → Fulfillment**：Ordering 发出 `OrderPlaced` 事件；Fulfillment 消费事件，开始拣货。
- **Fulfillment → Billing**：Fulfillment 发出 `ShipmentDispatched` 事件；Billing 消费事件，生成发票。
- **Ordering ↔ Billing**：共享 `CustomerId` 和 `Money` 类型。
```

模板中的链接是目标项目的路径示例，使用时按实际项目填写。

技能按以下方式判断采用哪种结构：

- 存在 `GLOSSARY-MAP.md`：阅读它，找到各上下文。
- 只有根目录的 `GLOSSARY.md`：单上下文。
- 两者都没有：第一个术语明确后，再创建根目录的 `GLOSSARY.md`。

存在多个上下文时，判断当前主题属于哪一个；如果不明确，就询问用户。

---

返回：[所属技能主文](https://github.com/duo2530/mattpocock-skills/wiki/engineering-domain-modeling) · [技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
