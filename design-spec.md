# Lecture Note HTML Skill 设计规范

本规范将 `dsh-zju-lecture-note` 阅读版 PDF 模板（`zju_lecture/handout_prelude.typ`、`typography-spec.md`、`format-spec.md`、`style.md`）一对一转译为现代网页排版体系。所有视觉参数均源自该项目的 `soft-palette` 与排版规范。

## 1. 配色系统（Soft Palette）

### 1.1 CSS 变量表

```css
:root {
  /* 画布与正文 */
  --bg: #FDFDFB;          /* 纸白：页面底色 */
  --ink: #1A1A1C;         /* 近黑：正文主体（对比度 17.06） */
  --muted: #6F7683;       /* 灰：边注、页码、时间码、次要信息（对比度 4.49） */
  --hairline: #DBDFE6;    /* 分隔线、答案左线、书写横线、代码边框 */
  --fillin: #8E97A3;      /* 正文填空线 */
  --rule: #93A6C4;        /* 封面横线、一级标题下横线 */
  --code-bg: #F6F7F9;     /* 代码块浅灰底 */

  /* 四色等权语义强调（对 #FDFDFB 对比度 5.25 ~ 6.36，极差 1.11 <= 1.2） */
  --thm: #33609B;         /* 蓝 · 结论族（对比度 6.27） */
  --def: #20705F;         /* 青绿 · 定义族（对比度 5.82） */
  --eg: #8F6218;          /* 琥珀 · 例子族（对比度 5.25） */
  --warn: #6350A8;        /* 紫 · 易错警示（对比度 6.36，仅行内不加框） */

  /* 9% 淡彩底色（由强调色向 --bg 混合 9%，与 handout_prelude.typ tint() 完全一致） */
  --thm-tint: #EBEFF2;
  --def-tint: #E9F0ED;
  --eg-tint: #F3EFE7;

  /* 时间线混合色 */
  --timeline-body: #383A40; /* 65% ink + 35% muted */
  --timeline-axis: #AEB3BC; /* 42% muted + 58% hairline */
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

- **宽屏桌面（`>= 1220px`）**：三列网格 `210px`（左粘性目录） + `minmax(0, 680px)`（主正文栏） + `240px`（右 Tufte 边注栏），列间距 `36px`，整体居中。
- **中等屏幕（`960px ~ 1219px`）**：目录收为顶栏抽屉，保留主正文栏 + 右边注栏。
- **平板与手机（`< 960px`）**：单栏流式正文，边注折叠为可点行内标记，零横向溢出。

## 4. 印刷与分享约束

- `@media print` 自动隐藏目录与移动端顶栏，防止 `.knot` / `.timeline-item` 孤立断页。
- 禁止使用任何商业专有字体作为首选；禁止添加霓虹色、渐变背景线、大圆角厚阴影卡片。
