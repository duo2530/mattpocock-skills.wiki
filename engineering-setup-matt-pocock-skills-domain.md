# 项目配置模板：领域文档

源文件：[skills/engineering/setup-matt-pocock-skills/domain.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/setup-matt-pocock-skills/domain.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 领域文档

工程技能探索代码库时，应按以下规则使用仓库领域文档。

### 探索前阅读

- 根目录的 **`GLOSSARY.md`**；或者：
- 根目录存在 **`GLOSSARY-MAP.md`** 时，阅读它，再阅读其中与当前主题有关的各上下文 `GLOSSARY.md`。
- **`docs/adr/`**：阅读即将修改领域的 ADR。多上下文仓库还要检查 `src/<context>/docs/adr/` 中局部决策。

如果某文件不存在，**直接继续，不作提示**。不要报告缺失，也不要提前建议创建。`/domain-modeling` 会在术语或决策真正明确后按需创建这些文档，可通过 `/grill-with-docs` 和 `/improve-codebase-architecture` 进入。

### 文件结构

单上下文仓库，大多数仓库属于此类：

```
/
├── GLOSSARY.md
├── docs/adr/
│   ├── 0001-event-sourced-orders.md
│   └── 0002-postgres-for-write-model.md
└── src/
```


多上下文仓库，根目录存在 `GLOSSARY-MAP.md`：

```
/
├── GLOSSARY-MAP.md
├── docs/adr/                          ← system-wide decisions
└── src/
    ├── ordering/
    │   ├── GLOSSARY.md
    │   └── docs/adr/                  ← context-specific decisions
    └── billing/
        ├── GLOSSARY.md
        └── docs/adr/
```


图中的 `system-wide decisions` 指全系统决策，`context-specific decisions` 指上下文专属决策。

### 使用术语表用语

输出中提及领域概念时，无论是 Issue 标题、重构提议、假设还是测试名称，都使用 `GLOSSARY.md` 中定义的术语。不要改用术语表明确要求避免的近义词。

需要的概念还未收录时，这是一个信号：要么你在创造项目不使用的语言，应重新考虑；要么确实缺少定义，应记下并交给 `/domain-modeling`。

### 指出 ADR 冲突

输出与已有 ADR 冲突时，明确说明，不要默默覆盖：

> 与 ADR-0007（事件溯源订单）冲突，但值得重新讨论，因为……

---

返回：[所属技能主文](https://github.com/duo2530/mattpocock-skills/wiki/engineering-setup-matt-pocock-skills) · [技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
