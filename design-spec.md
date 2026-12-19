# Lecture Note HTML Skill 设计规范

本规范将 `dsh-zju-lecture-note` 阅读版 PDF 模板（`zju_lecture/handout_prelude.typ`、`typography-spec.md`、`format-spec.md`、`style.md`）一对一转译为现代网页排版体系。所有视觉参数均源自该项目的 `soft-palette` 与排版规范。

## 1. 配色系统（Soft Palette）

### 1.1 CSS 变量表

```css
:root {
  /* 扁平纸面层次（零阴影、侧栏与正文同色纸白） */
  --bg: #FDFDFB;                    /* 整页与侧栏统一道林纸白 */
  --surface-raised: #FFFFFF;        /* 纯白控件/插图卡底 */
  --surface-recessed: #F4F5F7;      /* 浅灰代码块/时间戳底 */
  --surface-glass: rgba(253, 253, 251, 0.96);
  --surface-subtle: rgba(246, 247, 249, 0.78);

  /* 正文与细框线 */
  --ink: #1A1A1C;                   /* 近黑：正文主体（对比度 17.06） */
  --muted: #6F7683;                 /* 灰：边注、页码、时间码、次要信息（对比度 4.49） */
  --hairline: #E0E3E9;              /* 结构细线：分隔线、目录轴、表格线、代码边框 */
  --border-fine: rgba(212, 218, 227, 0.85);  /* 交互组件静默 1px 细框线 */
  --border-hover: rgba(147, 166, 196, 0.68); /* 交互组件悬停/激活 1px 灰蓝细框线 */
  --fillin: #8E97A3;                /* 正文填空线 */
  --rule: #93A6C4;                  /* 封面横线、一级标题下横线 */
  --code-bg: #F5F6F8;               /* 代码块浅灰底 */

  /* 四色等权语义强调（对 #FDFDFB 对比度 5.25 ~ 6.36，极差 1.11 <= 1.2） */
  --thm: #33609B;                   /* 蓝 · 结论族（对比度 6.27） */
  --def: #20705F;                   /* 青绿 · 定义族（对比度 5.82） */
  --eg: #8F6218;                    /* 琥珀 · 例子族（对比度 5.25） */
  --warn: #6350A8;                  /* 紫 · 易错警示（对比度 6.36，仅行内不加框） */

  /* 9% 淡彩底色（由强调色向 --bg 混合 9%，与 handout_prelude.typ tint() 完全一致） */
  --thm-tint: #EBEFF2;
  --def-tint: #E9F0ED;
  --eg-tint: #F3EFE7;

  /* 时间线混合色 */
  --timeline-body: #383A40;         /* 65% ink + 35% muted */
  --timeline-axis: #AEB3BC;         /* 42% muted + 58% hairline */

  /* 滚动条与交互色 */
  --scrollbar-thumb: #848E9E;       /* 细滚动条滑块（对 --bg 对比度 >= 3:1） */
  --scrollbar-thumb-hover: #6F7683; /* 悬停加深（WebKit 回退使用） */
  --scrollbar-track: transparent;   /* 透明轨道，保持纸面通透 */
  --selection-bg: rgba(51, 96, 155, 0.16);
  --hover-tint: rgba(51, 96, 155, 0.055);
  --scroll-offset: 28px;            /* 锚点跳转顶距（<=1219px 顶栏出现时自动升至 68px） */
}
```

### 1.2 语义归属表

| 颜色角色 | 适用组件与元素 |
| :--- | :--- |
| `--thm` 蓝 | `Theorem` / `Lemma` / `Proposition` / `Corollary` 框、`Proof` 末 QED 方块、直觉块 `.note` 左竖线与引导句、`.keypoint` 重点段、`.accent`、正文超链接、交叉引用 `@label`、`h1` 与 `h3` 标题、边注符号 `?` / `!` |
| `--def` 青绿 | `Definition` / `Axiom` / `Assumption` / `Notation` 框、`Remark` 标签、`.mark-key` 行内术语、来源标签 `.tag`、`h2` 标题 |
| `--eg` 琥珀 | `Example` 框、`Your turn` 练习块、`自测题` 题干框、`.gap` 待填空位 |
| `--warn` 紫 | `.warn` 易错点与常见陷阱（强制行内粗体，禁止做成方框） |
| `--muted` 灰 | 边注正文、封面 kicker / 副标题 / 日期、章节编号、时间线 `[HH:MM]`、`.aside`、`Proof.` 标签、`<summary>` 答案标签、图注、目录项 |

## 2. 字体与排印参数

### 2.1 字体栈（全开源可分发）

- **正文与标题 `--font-body` / `--font-heading`**：
  `"STIX Two Text", "LXGW WenKai", "Noto Serif SC", "Source Han Serif SC", Georgia, serif`
- **界面、方框标签、直觉块与边注 `--font-sans`**：
  `"Noto Sans", "Google Sans Flex", "LXGW WenKai", "Noto Sans SC", system-ui, sans-serif`
- **数学公式**：KaTeX 默认 `KaTeX_Main` / `STIX Two Math`。
- **等宽 `--font-mono`**：
  `"JetBrains Mono", "DejaVu Sans Mono", ui-monospace, SFMono-Regular, monospace`

### 2.2 字号、行距与缩进对照（PDF -> Web）

| 参数 | PDF 原值 | Web 规范值 | 说明 |
| :--- | :--- | :--- | :--- |
| 正文字号 | `11pt` | `17px` (`1.0625rem`) | 桌面舒适长读字号，移动端 `16px` |
| 正文行距 | `leading: 0.72em` | `line-height: 1.72` | 与 PDF 行间呼吸一致 |
| 正文段距 | `spacing: 0.95em` | `margin: 0 0 0.95em` | 略大于行间净空 |
| 正文对齐 | `justify: false` | `text-align: left` | 防止中文字距拉散 |
| 正文首行缩进 | `#h(2em)` | `text-indent: 2em` | 仅用于直接位于正文流的 `<p>` |
| `h1` 一级标题 | `15pt` / 上 24pt 下 12pt | `1.38em` / 上 `2.2em` 下 `1em` | 灰蓝编号 + 蓝标题 + `1.1px solid var(--rule)` 底线 |
| `h2` 二级标题 | `12.5pt` / 上 22pt 下 0.85em | `1.16em` / 上 `1.9em` 下 `0.85em` | 青绿粗体 |
| `h3` 三级标题 | `11.5pt` / 上 9pt 下 0.65em | `1.05em` / 上 `1.1em` 下 `0.65em` | 蓝粗体 |
| 块级公式间距 | 上下 `1.6em` | `margin: 1.6em 0` | 与段距解耦，居中，超宽可横向平滑滚动 |
| 行内公式留白 | 上 `0.12em` 下 `0.10em` | `padding: 0.12em 0.08em 0.1em` | 避免行内分式、上下标撞击邻行 |
| 列表间距与缩进 | 间距 `0.7em` / 缩进 `1.5em` | `padding-left: 1.5em`; `li + li { margin-top: 0.55em }` | 条目间留出呼吸 |
| 边注字号与行距 | `0.82em` / `leading: 0.5em` | `0.82rem` / `line-height: 1.52` | 右栏次要信息，不抢正文 |

## 3. 版心与响应式三栏布局

- **宽屏桌面（`>= 1220px`）**：主页面 `.page-shell` 始终在左缘预留侧栏槽位（`padding-left: calc(var(--toc-width) + 32px)`，`--toc-width` 默认 `240px`，`1220px ~ 1359px` 自适应收窄至 `212px`），主正文（`680px`）与右边注（`235px`）在剩余区域居中；左右留白近乎 1:1 对称，正文主体视觉重心精准落在视口中央。双栏结构 `.split-note` 在不与右栏 `.sidenote` 冲突时可自动向右拓宽至边注栏右缘（`.is-wide`），充分利用横向空间。
  - **原位无缝收起与悬停展开**：目录栏 `.toc-rail` 恒定顶天立地锚定在视口最左缘预留槽位中，与主画布同为纸白底色（`--bg`），无顶框、无底框、无内部横线分隔，仅以极轻 `1px` 右边线与正文区柔和过渡。点击「收起」后正文与右边注**零位移、纹丝不动**，侧栏平滑左移淡出，左缘出现 `48px` 悬停触发带与纸白扁平耳标 `.toc-edge-tab`；鼠标靠近左缘或点击/聚焦耳标时，侧栏原位通高滑入（零阴影、零顶/底框、零遮挡正文），点击「固定」后原位无缝锁定，状态持久化至 `localStorage`。
- **中等屏幕（`960px ~ 1219px`）**：目录收为顶栏抽屉（支持点击遮罩、关闭按钮或 `Escape` 关闭，打开时锁定背景滚动），保留主正文栏 + `220px` 右边注栏（同步收窄 `--sidenote-width: 220px` / `--col-gap: 28px` 避免边注溢出），并将 `--scroll-offset` 提升至 `68px` 防止锚点跳转被顶栏遮挡。
- **平板与手机（`< 960px` / `< 600px`）**：单栏流式正文，边注折叠为可点行内标记，双栏旁推 `.split-note` 自动退化为上下堆叠；`< 600px` 进一步收紧嵌套大纲缩进与框内边距，零横向溢出。

## 4. 滚动条、无障碍与微交互规范

- **统一细滚动条与高对比度适配**：长块级公式（`.katex-display`）、代码块（`pre`）、宽表格（`.table-wrap`）与目录栏（`.toc-rail`）统一使用标准 `scrollbar-width: thin` + `scrollbar-color: var(--scrollbar-thumb) var(--scrollbar-track)`（不在 `:hover` 动态改 `scrollbar-color` 以规避 WebKit 闪烁），并在 `@supports not (scrollbar-color: auto)` 中提供 `6px` 圆角胶囊状 `::-webkit-scrollbar` 回退；同时通过 `@media (prefers-contrast: more)` 自动提升滚动条、边框与次要文本对比度。
- **横向溢出渐隐提示**：`.katex-display`、`.table-wrap` 与 `pre` 均启用 `overscroll-behavior-x: contain` 与 `scroll-padding-inline: 2rem`，并在支持滚动驱动动画的浏览器中由脚本仅对实际存在横向溢出（`scrollWidth > clientWidth + 1`）的容器附加 `.has-x-overflow` 叠加 CSS `mask` 边缘渐隐提示（随滚动位置动态显隐），避免给未溢出的大量公式创建冗余遮罩层。
- **纯净扁平视觉（零阴影）**：全站不使用任何 `box-shadow` 或拟物高光渐变，侧栏与正文保持一致的 `#FDFDFB` 纸白通透画布，仅以极轻辅助灰阶（`--surface-raised` / `--surface-recessed`）、`1px` 利落细边框与微圆角建立层次：
  - **统一细框线 / 无框线交互组件**：所有交互控件遵循同一套极简规范——无框线（`transparent` 边框，用于「收起」与「返回顶部」）或统一 `1px solid var(--border-fine)` 细框线（用于移动端「目录」、自测题 `<summary>`、代码块「复制」与左缘耳标 `.toc-edge-tab`）；悬停统一过渡到 `1px solid var(--border-hover)` + `var(--hover-tint)` 淡蓝底，激活/展开统一过渡到 `var(--thm-tint)` + `var(--thm)`；边注圆章与移动端开关共享 `1px solid var(--border-hover)`；全局 `:focus-visible` 与锚点脉冲统一收细为 `1px`（高对比度偏好下自动加粗至 `2px`）。
  - **淡彩块与圆章**：编号框 `.knot`、练习块 `.yourturn` 与自测题 `.selftest` 在 9% 淡彩底色基础上配同色系 14% 细描边与左侧实线（`:target` 锚点脉冲使用无阴影 `outline` 过渡）；`.svg-figure--framed` 采用纯白细边插图框；右栏边注符号 `?`/`!` 采用扁平圆章与移动端开关呼应。
  - **浅灰信息块**：代码块 `pre`、行内 `code` 与时间线时间戳 `.timeline-time` 采用 `--surface-recessed` 纯色浅底 + `1px` `--hairline` 边框。
- **排印与原生交互增强**：
  - 根字号采用相对百分比（桌面 `106.25%` ≈ `17px`，移动端 `100%` ≈ `16px`）以尊重用户浏览器缩放偏好；标题启用 `text-wrap: balance`，正文与边注启用 `text-wrap: pretty`，`sub`/`sup` 归零 `line-height` 防止上下标撑歪行距。
  - 顶部极细 `2px` 阅读进度条 `.read-progress` 由 CSS `animation-timeline: scroll(root block)` 驱动，零 JS 开销。
  - 左侧目录采用基于缓存标题纵坐标的二分查找滚动监听（滚动热路径仅读取 `window.scrollY`，零 DOM 几何读取），统一通过 `.is-active` 与 `aria-current="location"` 同步焦点；侧栏跟随直接调整 `tocRail.scrollTop`（避免 `scrollIntoView()` 干扰正文平滑滚动），目录点击跳转通过 `scrollend`（配定时器兜底）完成锁定释放并兼容页底不可置顶章节；底部在长文档滚动后淡入极简「返回顶部」链接；页面顶部提供仅键盘聚焦可见的 `.skip-link`。
  - 编号框 `.knot` 按 `--knot-accent` 语义色触发 `:target` 脉冲高亮；自测题 `details.answer`（`contain: layout style`）通过 `::details-content`（`contain: layout style paint`）+ `interpolate-size: allow-keywords` 平滑展开/收起；`.lecture-section` 启用 `contain: layout style` 实现章节级布局隔离（不在 `.lecture-section` 上启用 `content-visibility: auto`，避免长章节跨屏滚动时整章解跳过卡顿与标题位置跳变；桌面端 `>= 960px` 通过负 `margin-inline-end` 与等宽 `padding-inline-end` 覆盖边注列并将 `.lecture-section .sidenote` 定位至 `right: 0`）；代码块 `pre` 由脚本自动挂载轻量悬停「复制」按钮；边注与宽双栏采用按章节分桶、读写分批的布局脚本，`ResizeObserver` 仅响应宽度变化，`details` `toggle` 延迟至 `block-size` 过渡结束后更新，并同步刷新目录标题位置缓存，避免展开动画期间逐帧回流。
  - 完整遵循 `@media (prefers-reduced-motion: reduce)` 动效降级与 WCAG 焦点可见性规范。

## 5. 精简笔记模式与内联 SVG 规范

针对手写笔记整理、公式推导提纲与复习速查表，提供精简笔记模式（`<body class="mode-concise">` 及独立启动模板 `template-concise.html`）：

### 5.1 简洁头部与紧致排印
- 使用左对齐紧凑标题区 `.note-header`（`.note-header-title` + `.note-header-meta`），替代居中封面 `.doc-cover`。
- 正文段落取消 `2em` 首行缩进，行高微收紧至 `1.66`，标题与块级公式上下间距更紧凑，适合密集推导与快速扫读。

### 5.2 逐级缩进与推导大纲
- **嵌套大纲 `.outline`**：无默认圆点，每向下一级自动左缩进并附带极细竖向参考线（二级实线 `--hairline`，三级虚线），清晰呈现推导层级。
- **显式层级类 `.indent-1` / `.indent-2` / `.indent-3`**：用于非列表的独立推导块缩进。
- **步骤记号 `.step-mark`**：适配手写数学笔记常见的 `1°`/`2°`、`1'`/`2'`（`.step-mark--def` / `.step-mark--eg`）与推导箭头 `⇒`（`.step-mark--arrow`）。

### 5.3 轻量标注与双栏旁推
- **行尾轻注 `.anno`**（可选 `--thm` / `--def` / `--eg` / `--warn` / `--block`）：放在公式或条件句末尾的小字括号说明（如`（波形）`、`（齐次边界）`）；短标注配 `.nowrap` 防止括号在行尾被拆散，较长标注或公式后直接用 `.anno--block` / `.line-break` 主动换行。
- **并列内容分行、长句拆分与连续推导块级化**：标题与图注启用 `text-wrap: balance`，正文与大纲项启用 `text-wrap: pretty`；并列枚举（`1°`/`2°`、`1'`/`2'`、`①`/`②`、`(1)`/`(2)`、`（1）`/`（2）`）、多组定解条件、多分号清单、多问例题以及估算可见长度 `>= 80` 字的密集句段，应主动拆为短 `<p>`、嵌套 `<ul class="outline">` 子项或 `<span class="line-break">` 分行；原稿明确列出的原始方程组、拆分方程组与分段函数 `\begin{cases}`、矩阵/行列式、多步推导链和长积分/求和均须忠实还原为独占一行块级公式 `$$...$$`（多行对齐使用 `aligned`），并在 `.outline li` / `.answer-body` / `.split-note` / `.knot` 内统一使用紧凑上下间距 `0.7em 0`。
- **星标提示 `.star-note`**（可选 `--thm` / `--warn`）：自动带 `※` 前缀的细左竖线提示块，用于关键记忆点、补充条件或边界情形（须使用块级 `<div class="star-note">` 或 `<p class="star-note">`）。
- **语义小标签 `.tag`**（默认青绿，可选 `--thm` / `--eg` / `--warn`）与 **柔和荧光下划线 `.hl`**（可选 `--thm` / `--def`）。
- **左右双栏推演 `.split-note`（仅限「左主右辅」，无冲突自动拓宽）**：左列（直接用 `<div>`，禁止 `.split-note-main`）放主推导步骤，右列 `.split-note-side`（字号 `0.85rem`、浅灰文字）仅放正交性依据、公式记忆口诀或 `※` 旁注，子列统一设 `min-width: 0` 防溢出；**禁止将等权并列的核心方法、拆分方程组或等价解法放入 `.split-note-side`**（此类内容应改用主栏等权 `<ul class="outline">`）。桌面端（`>= 960px`）下，非嵌套于 `.knot`/`.yourturn`/`.selftest`/`details`/`.note`/`.quoted`/`table` 且自身不含 `.sidenote` 的 `.split-note` 由按章节分桶的布局脚本检测本节边注纵向区间（含 `12px` 缓冲，读写分批、最多 4 轮单调收敛，并仅在宽度变化或 `details` 过渡结束后触发重排）：无边注冲突时自动附加 `.is-wide`，通过 `margin-inline-end: calc(-1 * (var(--col-gap) + var(--sidenote-width)))` 与 `grid-template-columns: minmax(0, 1fr) minmax(240px, calc(var(--sidenote-width) + 72px))`（`column-gap: var(--col-gap)`）拓宽至右边注栏右缘齐平；若存在冲突则自动退回主栏宽度；`< 960px` 自动移除 `.is-wide` 并退化为上下堆叠。

### 5.4 内联 SVG 配图系统（正文与右侧栏）
- **全量原图保真原则**：逐页核查原始笔记（手写、OneNote、PDF、课件或 Markdown）的**讲义、复习页及已精选作业/例题页**，凡含有配图处，转为 HTML 后**必须全部补全对应配图**；须结合原图视觉结构与知识点上下文使用语义化内联 `<svg>` 重绘，确保数学/物理/逻辑关系准确、比例协调、字形与配色融入整页纸白体系。作业题干附图紧跟题干 `<p>` 置于 `<details>` 外，解答附图放入 `.answer-body` 内（仅用主栏图或 `.svg-figure--compact`）。
- **放置位置、画布尺寸与宽高上限**（`:root` 统一通过 `--svg-*` 变量与 `.svg-figure svg { display: block; max-inline-size: 100%; max-block-size: var(--svg-fig-max-h); block-size: auto; margin-inline: auto; }` 约束，避免配图过度占空间）：
  - **正文主栏图** `<figure class="svg-figure svg-figure--framed">`：居中于 `680px` 主栏，容器默认 `max-inline-size: min(100%, 560px)`、SVG `max-block-size: 220px`，适合宽幅图、多子图并排、复杂流程图、密集坐标曲线与综合受力/循环图（推荐 `viewBox` 宽度 `520–620`、高度 `<= 240`）；中等宽度单图（`viewBox` 宽度 `<= 420`）应附加 `.svg-figure--compact`（容器 `max-inline-size: 420px`），极少数超宽多列对照图可显式加 `.svg-figure--wide`（`100%`）。
  - **右侧栏边图** `<figure class="svg-figure svg-figure--margin svg-figure--framed">`：桌面端（`>= 960px`）自动锚定在 `235px` 右侧边注栏（`960px ~ 1219px` 为 `220px`），由按章节分桶的布局脚本通过自动插入的零高度 `.margin-anchor` 定位，与 `.sidenote` 统一按 DOM 顺序防碰撞堆叠（间距 `14px`）并触发冲突 `.split-note` 退回主栏宽度；窄屏（`< 960px`）、误嵌套静态回退与 `@media print` 均收紧为 `max-inline-size: min(100%, 240px)` 居中回流，不隐藏在折叠按钮后；SVG 统一受 `max-block-size: 160px` 约束。推荐 `viewBox` 宽度 `210–240`、高度尽量控制在 `<= 180`（保持近 `1:1` 清晰字号且不过度拉长右栏），且须直接置于 `.lecture-section` 或顶层列表项中（严禁嵌套在 `details`、`.knot`、`.yourturn`、`.selftest`、`.note`、`.quoted`、`table` 或 `.split-note` 内）。
  - **双栏旁推配图** `.split-note-side .svg-figure`：容器 `max-inline-size: min(100%, 260px)`、SVG `max-block-size: 155px`，可将 `viewBox` 宽度 `220–260` 的紧凑图形放入 `.split-note-side` 与左侧推导步骤对照，窄屏堆叠时亦不会横向拉伸。
- **固有尺寸、无障碍与 ID 唯一性**：所有内联 `<svg>` 必须同时声明与 `viewBox="0 0 W H"` 一致的固有 `width="W" height="H"` 属性（防止窄画布 SVG 超过 `1:1` 拉伸并消除布局偏移），信息型 `<svg>` 须声明 `role="img"` 与准确的 `aria-label`（或子 `<title>`），配合 `<figcaption>` 标注图序与图题；同一文档内多张 SVG 的 `<defs>` 子元素（如 `<marker>`、`<clipPath>`）必须使用全页唯一 `id`（如 `fig-2-arrow-thm`）。
- **语义配色类（严禁硬编码色值）**：
  - 坐标与辅助：`.svg-axis`、`.svg-grid`、`.svg-curve-muted`（灰虚辅助线）
  - 曲线与矢量：`.svg-curve-thm`（蓝）、`.svg-curve-def`（青绿）、`.svg-curve-eg`（琥珀）、`.svg-curve-warn`（紫虚线）
  - 区域与节点：`.svg-fill-thm`、`.svg-fill-def`、`.svg-fill-eg`、`.svg-fill-warn`、`.svg-node`（修饰类仅限 `--def` / `--eg`，禁止臆造 `--thm`）、`.svg-dot`
  - 文字标注：`.svg-label`（可配 `--thm` / `--def` / `--eg` / `--warn`）、`.svg-label-muted`、`.svg-label-math`（衬线斜体数学符号）

## 6. 印刷与分享约束

- `@media print` 自动隐藏目录、进度条、复制按钮、悬浮触发器与移动端顶栏，取消公式/表格/代码块遮罩，还原 `.lecture-section`（`contain: none`、归零右扩展外/内边距）与 `.split-note.is-wide`（`margin-inline-end: 0` 防止印刷右缘溢出），设置 `h1, h2, h3 { break-after: avoid }` 与 `.knot` / `.timeline-item` / `.svg-figure` / `.split-note` / `.note` / `.star-note` / `pre` / `figure` 防孤立断页。
- `template.html` 与 `template-concise.html` 共享完全一致的超集 CSS 与脚本，任何组件均可在双模式下无损混用。
- 禁止使用任何商业专有字体作为首选；禁止添加霓虹色、渐变背景线、大圆角厚阴影卡片。
- **组件结构与类名强约束**：编号框 `.knot` 须按 `<section class="knot knot--thm|def|eg"><p><span class="knot-label">...</span><span class="knot-title">...</span><span class="knot-dot">.</span> ...</p></section>` 编写（禁止 `.knot-head` / `.knot-kind` / `.knot-body`）；边注 `.sidenote` 须完整包裹在 `.sidenote-wrap` 内配 `.sidenote-toggle` 与 `.sidenote-symbol`（禁止裸写或 `.sidenote--bang`）；证明 `.proof` 内使用 `<p>` 与末尾 `<span class="qed"></span>`；交付前对照样式表校验零未定义类名。
