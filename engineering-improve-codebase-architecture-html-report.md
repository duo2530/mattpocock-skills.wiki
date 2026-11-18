# 架构改进配套资料：HTML 报告格式

源文件：[skills/engineering/improve-codebase-architecture/HTML-REPORT.md](https://github.com/duo2530/mattpocock-skills/blob/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/engineering/improve-codebase-architecture/HTML-REPORT.md)

固定源码版本：`5863806dd4e15c63174bee4e7515a4256792ecfa`。

## HTML 报告格式

架构审查报告是一份放在操作系统临时目录的独立 HTML。Tailwind 和 Mermaid 通过 CDN 加载。Mermaid 擅长关系图；手写 div 和内联 SVG 适合体量图、剖面等更定制化的呈现。混合使用，不要全部依赖 Mermaid，否则会显得千篇一律。

### 页面框架

以下可执行 HTML 示例保持原样。`{{repo name}}` 替换为仓库名，标题意为“该仓库的架构审查”。自定义样式用于虚线接缝、手绘感箭头等 Tailwind 不便直接处理的细节。

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Architecture review for {{repo name}}</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script type="module">
      import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
      mermaid.initialize({ startOnLoad: true, theme: "neutral", securityLevel: "loose" });
    </script>
    <style>
      /* small custom layer for things Tailwind doesn't cover cleanly:
         dashed seam lines, hand-drawn-feeling arrow heads, etc. */
      .seam { stroke-dasharray: 4 4; }
      .leak { stroke: #dc2626; }
      .deep { background: linear-gradient(135deg, #0f172a, #1e293b); }
    </style>
  </head>
  <body class="bg-stone-50 text-slate-900 font-sans">
    <main class="max-w-5xl mx-auto px-6 py-12 space-y-12">
      <header>...</header>
      <section id="candidates" class="space-y-10">...</section>
      <section id="top-recommendation">...</section>
    </main>
  </body>
</html>
```


### 页头

仓库名、日期、简短图例：实线方框表示模块，虚线表示接缝，红箭头表示泄漏，深色粗边框表示深模块。不写介绍段落，直接进入候选方案。

### 候选卡片

图示承担主要解释工作，文字少而直白，自然使用 `/codebase-design` 术语。

每个候选使用一个 `<article>`：

- **标题**：简短，直接说明加深什么，例如“合并 Order 接收流水线”。
- **徽标行**：推荐强度，`Strong` 为翠绿、`Worth exploring` 为琥珀、`Speculative` 为灰蓝；另标依赖类别 `in-process`、`local-substitutable`、`ports & adapters` 或 `mock`。
- **文件**：等宽列表，`font-mono text-sm`。
- **前后图**：核心内容，两列并排，模式见下。
- **问题**：一句话说痛点。
- **方案**：一句话说改变。
- **收益**：项目符号，每项不超过 6 词，例如“测试只走一个接口”“定价逻辑不再泄漏”“删除 4 个浅包装层”。
- **ADR 提示**：需要时，用琥珀背景框写一行。

不写长段解释。如果一张图需要一段话才能看懂，就重画。

### 图示模式

按候选选择，混合使用。不要所有图都长一样，多样性也是目的。

#### Mermaid 图：适合依赖与调用流程

想表达“X 调 Y，Y 调 Z，关系很乱”时，用 Mermaid `flowchart` 或 `graph`。放在 Tailwind 卡片中融入页面，用 classDef 把泄漏标红、深模块标深色。表达“原来 6 次往返，现在 1 次”时，时序图很合适。

```html
<div class="rounded-lg border border-slate-200 bg-white p-4">
  <pre class="mermaid">
    flowchart LR
      A[OrderHandler] --> B[OrderValidator]
      B --> C[OrderRepo]
      C -.leak.-> D[PricingClient]
      classDef leak stroke:#dc2626,stroke-width:2px;
      class C,D leak
  </pre>
</div>
```


#### 手写方框与箭头：Mermaid 布局不合适时

模块用带边框和标签的 `<div>`。箭头用内联 SVG `<line>` 或 `<path>`，在相对定位容器上绝对定位。希望“修改后”呈现一个粗边框深模块、内部细节变灰时适用，Mermaid 难以表现准确的视觉分量。

#### 剖面图：适合层层转发的浅设计

堆叠横条 `h-12 border-l-4`，表示一次调用经过的层。修改前是 6 个几乎不做事的薄层，修改后是一个粗条，标注合并后的职责。

#### 体量图：适合接口与实现同样复杂的情况

每个模块画两个矩形，分别表示接口和实现。修改前接口矩形几乎与实现一样高，表示浅；修改后接口短、实现高，表示深。

#### 调用图折叠

修改前用嵌套方框表示调用树；修改后折叠成一个方框，原调用变成内部淡色内容。

### 样式

- 偏编辑排版，不要企业仪表盘感。留白充足，标题可选衬线字体，`font-serif` 搭配 stone、slate 很合适。
- 克制用色：一个强调色，翠绿或靛蓝，另用红色标泄漏、琥珀色标警告。
- 图高约 320px，前后并排无需滚动。
- 图内模块标签使用 `text-xs uppercase tracking-wider`，看起来是示意图而不是界面。
- 仅使用 Tailwind CDN 和 Mermaid ESM 脚本。其余静态，无应用代码，无 Mermaid 渲染之外的交互。

### 首选建议

一张较大的卡片，只放候选名、一句话理由，以及指向候选卡片的锚点。

### 语气

原文要求使用简洁直白的英语，但架构名词和动词必须来自 `/codebase-design`。简短不代表可以随意换词。

**准确使用：**module、interface、implementation、depth、deep、shallow、seam、adapter、leverage、locality，中文分别对应模块、接口、实现、深度、深、浅、接缝、适配器、能力收益、局部性。

**不要替换：**不要用 component、service、unit 代替 module；不要用 API、signature 代替 interface；不要用 boundary 代替 seam；本意为模块时，不要换用 layer、wrapper。

**合适的表达示例：**

- “Order 接收模块很浅：接口几乎和实现一样复杂。”
- “定价逻辑泄漏过了接缝。”
- “加深模块：一个接口，一个测试位置。”
- “两个适配器说明接缝有必要：生产用 HTTP，测试用内存实现。”

**收益条目**也用规范术语，例如“局部性：缺陷集中于一个模块”“能力收益：一个接口，N 个调用位置”“接口缩小，实现吸收包装层”。不要写“更好维护”“代码更干净”，这些词不在术语表，也没有具体说明收益。

不含糊，不铺垫，不说“值得注意的是”。能列条目就不写长句，能删的条目就删。创造新术语前，先找 `/codebase-design` 术语表中的已有词。

---

返回：[所属技能主文](https://github.com/duo2530/mattpocock-skills/wiki/engineering-improve-codebase-architecture) · [技能译文目录](https://github.com/duo2530/mattpocock-skills/wiki/Skills-zh-CN)
