# prototype：构建原型

源文件：[skills/engineering/prototype/SKILL.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/prototype/SKILL.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 技能元数据

```yaml
name: prototype
description: 构建一次性原型来回答设计问题。用户想检查状态模型或逻辑是否合理，或探索界面应该是什么样时使用。
```

## 原型

原型是**用来回答一个问题、之后可以丢弃的代码**。问题决定产出形式。

### 选择方向

根据用户请求、周围代码，或在用户在线时询问，判断要回答哪类问题：

- **“逻辑或状态模型合理吗？”** → [LOGIC.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-prototype-logic)。构建单个可分享的 HTML 文件，提供自由操作按钮和按标签页组织的引导演示，让非开发者也能操作状态机，验证纸上难以推理的场景。
- **“界面应该是什么样？”** → [UI.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-prototype-ui)。在同一路由上生成多个结构截然不同的界面方案，通过 URL 查询参数和底部悬浮栏切换。

两种产物差异很大，选错方向会浪费整个原型。如果问题确实含糊且联系不到用户，就按周围代码选择：后端模块偏逻辑，页面或组件偏界面，并在原型顶部注明假设。

### 两种方向共同遵守的规则

1. **从第一天就按一次性代码处理，明确标记。**放在未来实际使用位置附近，例如目标模块或页面旁，便于看出上下文；命名应让随便看一眼的人也知道这是原型。一次性 UI 路由遵守已有路由约定，不另创新的顶层结构。
2. **启动简单。**UI 原型只需项目任务运行器中的一条命令，例如 `pnpm <name>`、`python <path>`、`bun <path>`；逻辑演示是双击即可打开的单个 HTML 文件。启动时无需思考。
3. **默认不持久化。**状态放内存。持久化是原型可能要验证的对象，不应成为原型依赖。明确涉及数据库时，使用临时数据库或名称清楚标有“PROTOTYPE, wipe me”的本地文件。
4. **不做多余打磨。**不写测试，不做超出可运行要求的错误处理，不引入抽象。目的是快速学到东西。
5. **展示状态。**逻辑原型每次操作后，或 UI 原型每次切换后，都输出或渲染完整相关状态，让用户看见变化。
6. **结束后保存证据。**将验证过的决定融入正式代码，再把原型作为**一手资料**提交到 main 之外的临时分支，并在实现 Issue 中留下指向分支的引用。也在 Issue 或提交中记录答案，即结论及它解决的问题。main 只保留已验证的决定。

---

返回：[技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
