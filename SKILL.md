---
name: lecture-note-html-skill
description: 基于 dsh-zju-lecture-note 阅读版 PDF 模板（淡彩极简 + Tufte 右栏边注）的 HTML 课程笔记网站规范与生成技能。当用户要求制作课程讲义网页、将课堂笔记或 Markdown 转为阅读版 HTML 笔记网站、生成带右栏边注/淡彩定理框/速览时间线/交互式自测题的学术笔记页面，或要求按 dsh-zju-lecture-note 风格排版 HTML 学习资料时触发。
---

# Lecture Note HTML Skill

将课程讲义与学术笔记生成为「淡彩极简 + Tufte 右栏边注」风格的单文件或多页 HTML 阅读网站，完整复刻 `dsh-zju-lecture-note` 阅读版 PDF 模板（`handout_prelude.typ`）的配色、字形气质、组件语义与视觉克制原则，并针对网页阅读补充目录导航、交叉引用跳转、公式防溢出与可折叠自测题交互。

## When to Use

- 用户要求将课程讲义、复习资料或 Markdown 笔记生成 HTML 网页或静态笔记网站。
- 用户希望网页笔记保持 `dsh-zju-lecture-note` 阅读版 PDF 的纸白底色、四色等权淡彩语义、Tufte 右栏边注与速览时间线风格。
- 用户需要包含数学公式（KaTeX）、定理/定义/例题编号框、证明段与交互式自测题的学术阅读页面。

## Core Design Principles

1. **正文是主角，框框是例外**：绝大多数篇幅应为纸白底色上的近黑正文；只有「后面会被编号回指」或「构成整章骨架」的定义、定理、例题才放进淡彩框。
2. **语义定色，四色等权**：全站固定使用四组 WCAG AA 等权强调色（对纸白 `#FDFDFB` 对比度 5.25 至 6.36，极差 1.11），按内容类型而非装饰喜好选色。
3. **淡彩底色克制**：编号框底色统一由对应强调色向纸白 `#FDFDFB` 混合 9% 生成；直觉块、重点段、证明段、旁注、易错提示均不加底色块。
4. **中文阅读友好、结构分层与块级推导**：正文不启用两端对齐（避免中文字距被拉松），仅完整讲义的普通正文段落保留首行缩进 `2em`，块级公式与段距解耦；面对并列内容（`1°`/`2°`、`1'`/`2'`、`①`/`②`、`(1)`/`(2)`、`（1）`/`（2）`、多问例题或多条独立条件）及过长句段（约 `>= 80` 字、多分号清单或含多层语义的 `<p>`/`<li>`/`.star-note`/解答步骤）时，主动拆为短段落、嵌套 `<ul class="outline">` 子项或 `<span class="line-break">`，减轻阅读负担；连续大段公式推导、多步等式链、分段函数或矩阵/行列式优先使用独占一行的块级公式 `$$...$$`（多行对齐配 `aligned`）代替密集行内公式。
5. **网页原生增益**：在忠实还原 PDF 视觉的基础上，增加可收起且支持左侧悬停展开的目录栏、统一细滚动条与横向溢出渐隐提示、锚点回指脉冲高亮、`<details>` 原生可折叠自测题答案、窄屏自动折叠边注与打印样式表。

## Content and Pedagogical Constraints

生成或改写讲义与笔记内容时，必须遵守以下写作与教学约束：

- **推导深度**：讲清背后的物理图像或直觉，并给出完整、不跳步的逐层推导。
- **公式排版**：使用规范的 LaTeX 数学排版，关键公式与连续大段公式推导（多步 `=`/`\Rightarrow`/`\iff` 推导链、`\begin{cases}` 分段函数、`\begin{pmatrix}`/`\begin{vmatrix}`/`\begin{bmatrix}` 矩阵与行列式、`\displaystyle` 长积分/求和，以及例题与解答块中的密集推演）均优先单独成行展示（块级 `$$...$$` 独占一行，多步对齐使用 `\begin{aligned}...\end{aligned}`），仅将简短变量、短条件（如 `$x > 0$`）与紧凑单式保留在行内。
- **原文结构与方程组保真**：忠实于原始笔记的直观结构。凡原稿明确写出完整原始方程组（如 `\begin{cases}` 定解问题、线性叠加拆分后的子方程组、齐次化/延拓/分离变量方程组、联立方程组）、分步推导或二维表格处，必须还原为块级方程组与清晰结构，不得压缩成行内概述或省略；仅在核实原稿确有笔误时修正。
- **全量配图保真（原稿有画必有图）**：逐页核查**讲义、复习页及已精选作业/例题原稿**，凡含有配图（手绘图、电路图、光路图、函数/特性曲线、几何图形、积分/求解区域、受力/循环/波动示意图、复平面围道、指针/内存/数据结构图、流程图及粘贴示意图等），转为 HTML 后**必须全部保留并补全配图**，不得省略为纯文字。须参考原图内容与对应知识点上下文，使用语义化内联 `<svg>` 重绘（配色严格绑定 `soft-palette` CSS 类，不得硬编码色值）；作业题干附图紧跟题干 `<p>` 置于 `<details>` 外，解答附图放入 `.answer-body` 内（使用主栏图或紧凑图，禁止 `--margin`）。
- **教学范式**：采用「少量精简笔记作为引导」的方式，简洁、由点及面、层次清晰，以让读者真正学明白为核心。
- **语言风格**：全程使用中文；表达简洁、克制、严谨，减轻阅读负担；禁止冗余的空话套话，禁止无意义的转折和让步句。
- **禁止口号式与营销化用语**：严禁在封面副标题、章节标题、引导句、易错提示或边注中使用浮夸、空洞、教培口号式修饰语（如「考场秒杀技巧」「双雷区警示」「拆题神器」「新手第一大坑」「必背铁律」「保姆级」「考前兜底清单」「压轴神技」「瞪眼法」等），也禁止堆砌无信息量的元介绍文案（如「不跳步逐层推导 · X 大模块方法论」）。所有标题、标签与提示须保持学术克制，直指数学或学科内容本身（如「易错点」「多项式反解配凑法」「S-L 边界记忆规则」）。

## Semantic Color System

完整色值、对比度与 CSS 变量见 `design-spec.md`。核心映射如下：

- **纸白底色 `--bg`**：`#FDFDFB`（暖纸白，长读不刺眼）。
- **正文 `--ink`**：`#1A1A1C`（近黑主体）。
- **次要 `--muted`**：`#6F7683`（边注、页眉页脚、时间码、目录项、Proof 标签）。
- **结构线 `--hairline` / `--rule` / `--fillin`**：`#DBDFE6` / `#93A6C4` / `#8E97A3`。
- **蓝 `--thm`（`#33609B`，9% 淡底 `#EBEFF2`）**：结论族（Theorem / Lemma / Proposition / Corollary、Proof QED 方块、直觉左竖线、重点段、链接、一级与三级标题、边注符号）。
- **青绿 `--def`（`#20705F`，9% 淡底 `#E9F0ED`）**：定义族（Definition / Axiom / Assumption / Notation、Remark、行内术语 `.mark-key`、来源标签、二级标题）。
- **琥珀 `--eg`（`#8F6218`，9% 淡底 `#F3EFE7`）**：例子族（Example、Your turn 练习块、自测题题干框、待填空位 `.gap`）。
- **紫 `--warn`（`#6350A8`，不加框）**：易错警示（行内粗体，不占方框预算）。

## Visual Budget and Degradation Order

生成内容前按以下预算把控版面密度：

- **编号框（定义/定理/引理/命题/推论/公理/假设/记号/例）**：每个最小小节合计 `<= 2` 个；全篇「方框 : 正文段落」理想 `<= 1 : 8`，超过 `1 : 4` 必须降级。
- **直觉块 `.note`**：每节 `<= 1` 个（无底色，仅 `1.5px` 蓝左竖线，无「直觉」前缀）。
- **练习块 `.yourturn`**：每节 `<= 1` 个。
- **右栏边注 `.sidenote` / `.recall`**：每节 `1-2` 条，位于右侧边注栏，不挤占正文版心。
- **行内强调 `.mark-key` / `.accent` / `.warn` / `.aside`**：每节 `2-3` 处。

需要突出某句话时按降级顺序选取，够用即止：

1. `.mark-key`（青绿粗体术语）
2. `.accent`（蓝色粗体结论）或 `.warn`（紫色粗体易错点）
3. 斜体或 `.aside`（灰色小字弱注）
4. `hr.divider`（极浅横线切分）
5. `.note`（细蓝左竖线轻块，无底色）
6. `.knot` 编号框（仅在需要编号回指时使用）

## Steps

### 1. 选择模式与读取模板

- **完整讲义模式**（默认，适合课程回放、完整章节讲义、含封面与时间线）：以 `template.html` 为起点。
- **精简笔记模式**（适合手写笔记整理、公式推导提纲、复习速查卡）：以 `template-concise.html`（`<body class="mode-concise">`）为起点，使用紧凑左对齐标题 `.note-header`，取消正文 `2em` 首行缩进，优先采用逐级缩进大纲与轻量标注。
- 查阅 `design-spec.md` 确认组件 HTML 结构、CSS 变量、字体栈与响应式断点，保留完整 CSS 样式表、KaTeX 配置、目录滚动高亮与侧栏收起/悬停脚本，不要另起一套违背淡彩极简原则的卡片/渐变/重阴影样式。

### 2. 映射内容结构

将讲义或 Markdown 按以下规则映射到语义 HTML（详细标签见 `design-spec.md`）：

- **封面区 `.doc-cover`**：居中对称版心；依次为可选全大写 `kicker`、粗体蓝标题、`32%` 宽 `rule` 横线、副标题、作者与日期；其下可用 `.quoted` 引用块列出课程来源、时长与 ASR 复核说明。
- **速览时间线 `.timeline`**：用于「本课速览」（`>= 2` 条），无底色无外框，左侧圆点虚线轴 + 空心圆节点，右侧等宽 `[HH:MM-HH:MM]` + 粗体板块名 + 柔和炭灰一句话要点。
- **章节容器与标题**：正文各章须各自包裹在顶层 `<section class="lecture-section">` 内（不要嵌套，且 `.sidenote`、`.split-note`、`details.answer` 均置于所属章节内），以启用 `contain: layout style` 章节级布局隔离、按章节分桶的边注布局与缓存偏移目录定位；`h1` 自动或统一带灰蓝章节编号 + 蓝标题 + `rule` 细横线，`h2` 青绿粗体，`h3` 蓝粗体，切勿在正文标题里重复手写冲突编号。
- **编号框 `.knot`**：按 `.knot--thm` / `.knot--def` / `.knot--eg` 分配色系，附带稳定 `id`（如 `id="thm-1"`）供正文 `<a class="xref" href="#thm-1">` 回指。**严格复用模板结构**：`<section class="knot knot--thm|def|eg" id="..."><p><span class="knot-label">定理 1</span><span class="knot-title">（标题）</span><span class="knot-dot">.</span> 正文…</p></section>`，严禁臆造未定义的 `.knot-head` / `.knot-kind` / `.knot-body`（否则标签退回普通正文样式）；例题支持「题目 / 切入点 / 关键步骤 / 易错点」分段。
- **非框装置**：`[直觉]` 用 `.note`（紧随列表一并收入，有引导句用 `.note-lead`）；`[证明]` 用 `.proof`（内用 `<p>` 包裹，斜体 `<span class="proof-label">Proof.</span>` + 末段 `<span class="qed" aria-hidden="true"></span>`）；`[旁注]` 用 `.remark`；`> [!IMPORTANT]` 用 `.keypoint`（蓝色首行缩进段落）；`.star-note` 使用块级标签（`<div class="star-note">` 或 `<p class="star-note">`）。
- **边注 `.sidenote`**：桌面端自动定位到右侧边注栏并与锚点行齐平；**必须完整套用模板包装** `<span class="sidenote-wrap"><button class="sidenote-toggle" type="button" aria-expanded="false" aria-label="查看边注">?</button><span class="sidenote"><span class="sidenote-symbol">?</span> 内容</span></span>`（`[边注!]` 将 `?` 改为 `!`），严禁裸写 `<span class="sidenote">` / `<aside class="sidenote">` 或臆造 `.sidenote--bang`。
- **自测题**：题干放 `.selftest`（琥珀框 + 「自测题 n」标签），答案紧随其后放在框外的 `<details class="answer"><summary>答案</summary>...</details>` 中，实现网页端原生主动回忆。
- **数学公式**：保留标准 LaTeX（`$...$` 行内、`$$...$$` 独占一行块级），通过 KaTeX 渲染；块级长公式配备极细淡色滚动条与边缘渐隐溢出提示，支持平滑横向滚动防溢出；行内高公式自动留足上下间距，防止分式压行。
- **精简笔记组件（`mode-concise` 及通用可用）**：
  - **逐级缩进大纲**：用嵌套 `<ul class="outline">`（或 `.indent-1`~`.indent-3`）配合 `.step-mark`（`1°`/`2°`、`1'`/`2'`、`⇒`）还原推导层级，避免为每个步骤套方框。
  - **轻量标注与双栏旁推**：行尾补充用 `.anno`（如`（波形）`、`（齐次边界）`），重点提醒用 `.star-note`（`※`），分类标记用 `.tag`，关键结论用 `.hl`；左右并排推导/旁注用 `.split-note`（桌面端 `>= 960px` 在不位于 `.knot`/`.selftest`/`details`/`.note`/`.quoted`/`table` 内且不与右栏 `.sidenote` 纵向冲突时，由布局脚本自动加 `.is-wide` 拓宽至右边注列右缘；若自身含边注或存在纵向重叠则自动退回主栏宽度）。**`.split-note` 仅用于「左主右辅」**：右列 `.split-note-side` 字号更小、文字置灰且宽屏右移边注列，严禁将等权并列的核心方法、拆分方程组或等价解法放入 `.split-note-side`，须用主栏等权 `<ul class="outline">` 并列展示。
  - **内联 SVG 配图（正文与右侧栏双位支持与尺寸约束）**：凡原始笔记含配图或知识点需图形直观阐释处，均应参考原图与知识点上下文绘制 `<figure class="svg-figure">`。宽幅图、多子图、复杂流程图与密集标注图放入正文主栏（`.svg-figure.svg-figure--framed`，容器 `max-inline-size: 560px`、SVG `max-block-size: 220px`，推荐 `viewBox` 宽度 `520–620`；中等宽度单图 `<= 420` 附加 `.svg-figure--compact` 限宽 `420px`）；紧凑单图、函数草图、几何/围道/受力/内存小图可放入右侧边注栏（`.svg-figure.svg-figure--margin.svg-figure--framed`，桌面端 `>= 960px` 自动锚定右栏并与 `.sidenote` 防碰撞排布，窄屏与打印收紧至 `240px` 居中回流，SVG `max-block-size: 160px`，推荐 `viewBox` 宽度 `210–240`、高度 `<= 180`，且不得嵌套于 `details`/`.knot`/`.selftest`/`.note`/`.quoted`/`table`/`.split-note` 内）；亦可放入 `.split-note-side`（限宽 `260px`、限高 `155px`）与左侧推导对照。所有 `<svg>` 必须同时声明与 `viewBox="0 0 W H"` 一致的固有 `width="W" height="H"` 属性（防止窄画布超 1:1 拉伸）、`role="img"` 与 `aria-label`，统一复用 `.svg-axis` / `.svg-grid` / `.svg-curve-*` / `.svg-fill-*` / `.svg-label*` 语义类，且同页不同 SVG 的 `<defs>` 内 `id`（如 `<marker>`）须全局唯一。

### 3. 多页课程站点扩展（仅当用户需要多讲合集时）

- 单讲笔记输出为单个自包含 `.html` 文件，便于直接打开或分享。
- 多讲课程网站将 `template.html` 中的 `<style>` 与 `<script>` 抽为公共 `assets/lecture.css` 与 `assets/lecture.js`，并在左侧目录栏顶部增加课程讲次切换列表或返回 `index.html` 总览页的链接。

### 4. 校验交付质量

交付前逐项核对：

- 配色完全符合 `soft-palette`，未引入额外高饱和色、渐变线、花哨卡片阴影或重边框。
- 每节编号框数量 `<= 2`，正文仍为绝对视觉主角。
- 中文正文段落 `text-align: left` 且 `text-indent: 2em`，框内/直觉块/时间线/列表内不出现多余缩进。
- 桌面宽屏下右栏边注与右栏边图（`.svg-figure--margin`）彼此及与正文无重叠、无冲突 `.split-note` 正常拓宽至右边注列且与右栏元素零重叠、目录栏支持收起与左侧悬停展开、窄屏下无横向滚动条溢出、长公式细滚动条美观且可完整查看不冲破容器。
- 原始笔记（含讲义、复习页与已精选作业/例题）中所有配图均已参考原图及知识点上下文以语义化内联 SVG 补全（无硬编码色值、同页 `<defs>` `id` 无重名、均含与 `viewBox` 一致的 `width`/`height` 及 `role="img"`/`aria-label`/`<figcaption>`，且宽高符合分档上限不过度占空间）；作业题干附图紧跟题干 `<p>` 置于 `<details>` 外。
- 严格复用模板组件结构且**零未定义 CSS 类名**：对照公共样式表检查所有 `class="..."`，确认每个 `.knot` 必含 `.knot-label`（无 `.knot-head`/`.knot-kind`/`.knot-body`），`.sidenote-wrap` / `.sidenote-toggle` / `.sidenote` / `.sidenote-symbol` 数量严格相等，未引入 `.sidenote--bang`、`.svg-node--thm`、`.split-note-main` 等臆造类名。
- 等权并列内容未误放入 `.split-note-side`；原稿明确的方程组、拆分方程组、分步推导与表格均已忠实还原为块级呈现；长句与密集段落（约 `>= 80` 字或多分号清单）已拆分为短段落、嵌套列表或 `<span class="line-break">`。
- 所有自测题 `<details>` 可正常展开收起，所有交叉引用链接 `href="#..."` 均有对应目标 `id`。
- 内容表达符合写作与教学约束：物理图像/直觉清晰、推导完整不跳步、关键公式单独成行且 LaTeX 规范、全程中文克制严谨，无空话套话、无口号式/教培腔修饰语及无意义转折让步句。

## Gotchas

- **避免口号化与元介绍冗余**：转换已有讲义或复习稿时，若原文带有「秒杀」「雷区」「神器」「保姆级」「大坑」「兜底」等口号式表达或空泛的封面宣传副标题，生成 HTML 时必须主动改写为简洁平实的学科表述或直接删除，保持笔记极简与阅读聚焦。
- **避免两端对齐**：中文网页若设 `text-align: justify`，短行或含行内公式的行会出现难看的字距空洞，必须保持 `left`。
- **严禁臆造未定义类名或错写组件骨架**：`.knot` 必须使用 `.knot-label` / `.knot-title` / `.knot-dot`（禁止 `.knot-head` / `.knot-kind` / `.knot-body`）；`.sidenote` 必须完整包裹在 `.sidenote-wrap` 内配 `.sidenote-toggle` 与 `.sidenote-symbol`（禁止裸写或 `.sidenote--bang`）；SVG 节点修饰类仅有 `.svg-node--def` 与 `.svg-node--eg`（无 `.svg-node--thm`）；`.split-note` 左列直接用 `<div>`（无 `.split-note-main`）。交付前须用脚本对照样式表核验未知类名清零。
- **避免将等权内容降级为 `.split-note-side`**：`.split-note-side` 是浅灰小字的次要旁注栏；诸如「低频短路时间常数法 / 高频开路时间常数法」、线性叠加拆出的两个子方程组、并列的等价解法等同等重要的内容，必须放在主栏用等权 `<ul class="outline">` 并列展示。
- **并列内容分行、长句拆分与连续推导块级化**：单行或单段中出现并列枚举（`1°`/`2°`、`1'`/`2'`、`①`/`②`、`(1)`/`(2)`、`（1）`/`（2）`）、多组独立定解条件、多分号清单、多问例题，或长句/密集段落（估算可见长度 `>= 80` 字、含多层语义）时，主动拆为短 `<p>`、嵌套 `<ul class="outline">` 子项或 `<span class="line-break">` 分行；连续多步公式推导、原始及拆分方程组（`\begin{cases}`）、矩阵/行列式或带 `\displaystyle` 的长表达式改用块级 `$$...$$`（多行推导配 `aligned`）代替行内公式；短括号尾注（如 `（$0 < r < a$）`）可加 `.nowrap` 避免括号被孤立折到下一行，较长说明用 `.anno--block` 独立成行。
- **避免滥用方框**：不要把每个小节总结、每个公式或易错点都做成带底色卡片；易错点用行内 `.warn`，重点段用 `.keypoint`，直觉用无底色 `.note`。
- **避免商业字体硬绑定**：字体栈优先开放字体（`STIX Two Text`、`LXGW WenKai`、`Noto Serif SC`、`Noto Sans`、`JetBrains Mono`），让任何操作系统打开都保持接近 PDF 阅读版的学术观感。
- **边注重叠防护**：同一段或紧邻两行有多条边注时，需由页面内置的轻量定位脚本做防碰撞下移，避免两段边注文字叠在一起。
- **按章节隔离长文布局（避免章节级 `content-visibility: auto`）**：正文各章统一放在顶层 `<section class="lecture-section">` 中，避免把 `.sidenote`、`.split-note` 或 `details.answer` 裸露在章节外或嵌套 `.lecture-section`；桌面端每个章节向右扩展覆盖边注列并通过等宽 `padding-inline-end` 保持正文宽度，配合 `contain: layout style` 隔离 `details.answer` 展开对其他章节的回流影响。不要对大体积 `.lecture-section` 启用 `content-visibility: auto`，以免上下滚动跨章时集中解跳过引发卡顿、高度跳变或目录焦点错乱。
- **公式分隔符与 HTML 小于号转义**：在 HTML 文本中使用 KaTeX 自动渲染时，普通货币符号 `$` 需避开或使用 `<span>$`，块级 `$$` 单独成段；公式中紧贴字母的小于号（如 `0<x<l`、`0<r<a`）必须写为 `0 &lt; x &lt; l` 避免被浏览器误解析为 HTML 标签。
- **SVG 配图尺寸与右栏边图防错**：原始笔记含配图时严禁省略；每个内联 `<svg>` 必须带与 `viewBox` 一致的 `width`/`height` 属性并遵循分档宽高上限（正文 `560×220`、紧凑单图 `.svg-figure--compact` `420×220`、右栏边图 `240×160`、双栏旁推 `260×155`），防止缺省宽高导致小图被拉满栏宽或高图挤压版面；右栏边图 `.svg-figure--margin` 须直接放在 `<section class="lecture-section">` 或顶层列表项中（避开 `details`/`.knot`/`.split-note` 等容器），`viewBox` 宽度控制在 `210–240`、高度尽量 `<= 180`；同页多张 SVG 若都使用箭头 `<marker>`，须为每张图的 `id` 加独立前缀（如 `fig1-arrow-thm`、`fig2-arrow-thm`）避免 DOM `id` 冲突。
- **避免与 KaTeX 内部类名冲突**：KaTeX 渲染 `\bar`、`\hat`、`\tilde`、`\vec` 等重音符号时会生成 `.katex .accent`，必须在样式表中通过 `.katex .accent { font-weight: inherit; color: inherit; }` 隔离，防止行内强调类 `.accent` 误将带顶标变量染蓝加粗。
