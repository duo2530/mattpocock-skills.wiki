# 工程技能目录

源文件：[skills/engineering/README.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/README.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## 工程技能

原作者日常编写代码时使用的技能。

### 用户调用

只能由用户手动输入名称调用。Claude Code 使用 `disable-model-invocation: true`；Codex 在 `agents/openai.yaml` 中使用 `policy.allow_implicit_invocation: false`。

- **[ask-matt](https://github.com/duo2530/mattpocock-skills/wiki/engineering-ask-matt)**：询问什么技能或流程适合当前情况，是用户调用型技能的导航。
- **[grill-with-docs](https://github.com/duo2530/mattpocock-skills/wiki/engineering-grill-with-docs)**：追问并建立领域模型，明确术语，及时更新术语表和 ADR。
- **[triage](https://github.com/duo2530/mattpocock-skills/wiki/engineering-triage)**：通过分诊状态机处理 Issue。
- **[improve-codebase-architecture](https://github.com/duo2530/mattpocock-skills/wiki/engineering-improve-codebase-architecture)**：扫描加深模块机会，生成可视化 HTML 报告，再深入讨论选中方案。
- **[setup-matt-pocock-skills](https://github.com/duo2530/mattpocock-skills/wiki/engineering-setup-matt-pocock-skills)**：配置问题跟踪、标签和领域文档布局，每仓库一次。
- **[to-spec](https://github.com/duo2530/mattpocock-skills/wiki/engineering-to-spec)**：将当前对话整理成规格并发布到问题跟踪系统。
- **[to-tickets](https://github.com/duo2530/mattpocock-skills/wiki/engineering-to-tickets)**：拆分计划、规格或对话为贯通各层的任务，明确阻塞依赖，本地用文字，在线用原生关系。
- **[implement](https://github.com/duo2530/mattpocock-skills/wiki/engineering-implement)**：实现规格或任务，在约定测试接缝上运行 TDD，提交前代码审查。
- **[implement-spec](https://github.com/duo2530/mattpocock-skills/wiki/engineering-implement-spec)**：将整份规格实现到一个集成分支，按任务依赖图并行执行可开始任务，最后统一审查。
- **[wayfinder](https://github.com/duo2530/mattpocock-skills/wiki/engineering-wayfinder)**：大型工作跨会话规划为共享决策地图，逐项解决直到路线清晰。
- **[retro](https://github.com/duo2530/mattpocock-skills/wiki/engineering-retro)**：会话后按严重度建议改善导航、自动检查、规范、引导文件和工具等环境。

### 模型调用

模型和用户都能调用，描述包含丰富触发条件，便于模型自主选择。

- **[prototype](https://github.com/duo2530/mattpocock-skills/wiki/engineering-prototype)**：一次性原型回答设计问题，状态或逻辑用单个可分享 HTML，界面用多个可切换方案。
- **[diagnosing-bugs](https://github.com/duo2530/mattpocock-skills/wiki/engineering-diagnosing-bugs)**：复杂缺陷和性能退化诊断，建立能失败的循环、最小化、提出假设、埋点、修复、回归测试。
- **[research](https://github.com/duo2530/mattpocock-skills/wiki/engineering-research)**：后台代理查阅可信一手资料，将带引用的结果存为仓库 Markdown。
- **[tdd](https://github.com/duo2530/mattpocock-skills/wiki/engineering-tdd)**：测试驱动开发，原目录描述为红灯、绿灯、重构流程，逐个纵向切片实现功能或修复缺陷。
- **[domain-modeling](https://github.com/duo2530/mattpocock-skills/wiki/engineering-domain-modeling)**：质疑术语、用具体场景检验概念，及时维护术语表和 ADR。
- **[codebase-design](https://github.com/duo2530/mattpocock-skills/wiki/engineering-codebase-design)**：设计深模块的共同原则和术语，小接口、清晰接缝、通过接口测试。
- **[code-review](https://github.com/duo2530/mattpocock-skills/wiki/engineering-code-review)**：相对固定基准，从规范及 Fowler 常见代码问题、需求符合性两个维度并行审查。
- **[pr](https://github.com/duo2530/mattpocock-skills/wiki/engineering-pr)**：PR 正文组织，最小变更图示、前后验证证据、单向或双向门风险判断和影响范围。
- **[wizard](https://github.com/duo2530/mattpocock-skills/wiki/engineering-wizard)**：生成交互 bash 向导，带人完成只能人工执行的基础设施、凭据、CI 密钥、后台操作或迁移切换。

译注：目录对 TDD 的概括包含重构，但同一固定版本的 `tdd/SKILL.md` 明确把重构放在审查阶段，使用时应阅读技能主文的具体规则。

---

返回：[技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
