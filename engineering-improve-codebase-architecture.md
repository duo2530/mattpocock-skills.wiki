# improve-codebase-architecture：改善代码库架构

源文件：[skills/engineering/improve-codebase-architecture/SKILL.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/improve-codebase-architecture/SKILL.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 技能元数据

```yaml
name: improve-codebase-architecture
description: 扫描代码库中可加深模块的机会，生成可视化 HTML 报告，再围绕用户选中的方案逐步追问。
disable-model-invocation: true
```

## 改善代码库架构

找出架构中的阻力，提出将浅模块变为深模块的重构机会。目标是提高可测试性，并让 AI 更容易理解和浏览。

以项目领域模型为依据，使用共同设计术语：

- 通过 Skill 工具调用 `codebase-design`，获取模块、接口、深度、接缝、适配器、能力收益、局部性，以及删除检验、接口就是测试入口、一个适配器是假想接缝、两个才是真实接缝等原则。所有建议都准确使用这些术语，不随意换成组件、服务、API 或 boundary。
- `GLOSSARY.md` 的领域语言帮助命名合适接缝，`docs/adr/` 记录本命令不应无故重新争论的决定。

### 流程

#### 1. 探索

**扫描前先定范围，遵循不为尚无需要的东西提前设计的原则。**加深模块的价值在于使未来修改更容易，因此重点关注近期经常变化的部分。先决定看哪里：

- 用户已指定模块、子系统或痛点时直接采用，不再推断。
- 否则查看足够长的提交历史 `git log --oneline`，找出反复出现的文件和领域热点，优先关注。修改分散、没有热点时再扩大范围。

先阅读项目 `GLOSSARY.md` 和相关 ADR。

再用全新上下文窗口启动子代理探索。不要机械套规则，顺着代码记录遇到的阻力：

- 理解一个概念是否需要在很多小模块间跳转？
- 哪些模块很浅，接口几乎和实现一样复杂？
- 哪些纯函数只是为了测试被抽出，真正缺陷却藏在调用方式中，缺少局部性？
- 哪些紧耦合模块的细节泄漏过了接缝？
- 哪些部分没有测试，或难以通过当前接口测试？

对疑似浅模块应用**删除检验**：删除它会让复杂性集中，还是仅把复杂性搬走？能使复杂性集中，就是值得关注的信号。

#### 2. 用 HTML 报告展示候选方案

在操作系统临时目录生成独立 HTML，不写入仓库。优先 `$TMPDIR`，否则 `/tmp`，Windows 使用 `%TEMP%`。命名 `<tmpdir>/architecture-review-<timestamp>.html`，每次新文件。Linux 用 `xdg-open <path>`、macOS 用 `open <path>`、Windows 用 `start <path>` 打开，并告知绝对路径。

通过 CDN 加载 **Tailwind** 排版和样式，通过 CDN 加载 **Mermaid** 表达关系图、流程图和时序图。混用 Mermaid 与手写 CSS、SVG：调用图、依赖、时序用 Mermaid；体量图、剖面、折叠动画等更适合手写 div 或 SVG。每个候选方案都有**修改前后对照图**，充分可视化。

每张卡片包含：

- **文件**：涉及哪些文件和模块。
- **问题**：现有架构为何造成阻力。
- **方案**：用直白语言说明会改变什么。
- **收益**：用局部性、能力收益解释，并说明测试如何改进。
- **前后图**：并排定制绘图，展示浅模块如何加深。
- **推荐程度**：`Strong`、`Worth exploring` 或 `Speculative`，显示为徽标，分别表示强烈推荐、值得探索、尚属推测。

结尾增加**首选建议**，说明最先处理哪个以及理由。

领域用语来自 `GLOSSARY.md`，架构用语来自 `/codebase-design`。例如术语表有 Order，就说“Order 接收模块”，不要用 FooBarHandler，也不要说 Order 服务。

**ADR 冲突**：只有实际阻力足以值得重新讨论 ADR 时才列出，卡片明确标记，例如“与 ADR-0007 冲突，但值得重新讨论，因为……”。不要罗列所有被 ADR 禁止的理论重构。

完整 HTML 框架、图示模式和样式见 [HTML-REPORT.md](https://github.com/duo2530/mattpocock-skills/wiki/engineering-improve-codebase-architecture-html-report)。

暂时**不要提出接口设计**。文件写好后，问用户“想深入探索哪一个？”

#### 3. 逐轮追问

用户选定后，通过 Skill 工具调用 `grilling`，共同梳理决策树：约束、依赖、深模块形态、接缝后包含什么、哪些测试保留。

决定明确时立即更新相关文档，通过 `domain-modeling` 保持领域模型同步：

- **新模块采用术语表尚未收录的概念命名？**添加术语，文件不存在时按需创建。
- **讨论中明确了模糊术语？**当场更新。
- **用户以关键理由拒绝候选方案？**建议 ADR：“要记录为 ADR，避免未来架构审查再次建议吗？”只有未来探索者确实需要这个理由才能避免重复建议时才提议；“目前不值得”等暂时原因和显而易见理由略过。
- **想探索其他接口？**调用 `codebase-design`，采用其多方案并行设计流程。

---

返回：[技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
