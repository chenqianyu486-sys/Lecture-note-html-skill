# Lecture-note-html-skill

基于 [`dsh-zju-lecture-note`](https://github.com/chenqianyu486-sys/dsh-zju-lecture-note) 阅读版 PDF 模板（`handout_prelude.typ`）转译的「淡彩极简 + Tufte 右栏边注」HTML 课程笔记网站规范与 Agent Skill。

## 目录结构

```text
Lecture-note-html-skill/
├── SKILL.md                  # Agent Skill 主指令与触发定义
├── README.md                 # 项目说明与上游致谢
├── LICENSE                   # MIT 开源许可证
├── design-spec.md            # 完整 CSS 变量、字形栈、双模式组件与内联 SVG 规范
├── template.html             # 完整讲义版 HTML 启动模板（含封面 / 时间线 / 自测题）
└── template-concise.html     # 精简笔记版 HTML 启动模板（含逐级缩进 / 轻量标注 / 内联 SVG）
```

## 核心特性

- **四色等权淡彩系统**：完整沿用 `soft-palette`（纸白 `#FDFDFB`、蓝结论 `#33609B`、青绿定义 `#20705F`、琥珀例题 `#8F6218`、紫易错 `#6350A8`）与 9% 纸白混色框底，对纸白对比度保持在 `5.25 ~ 6.36`（极差 `1.11 <= 1.2`）。
- **正文优先的视觉克制**：每最小小节编号框 `<= 2`、全篇「方框 : 正文」理想 `<= 1 : 8`；直觉块无底色、易错点行内紫色不加框、证明段无框配行末 QED 蓝方块。
- **Tufte 右栏边注**：桌面端自动推入右侧边注栏并与锚点行对齐、内置防碰撞下移；移动端自动折叠为行内可点击标记。
- **双模式支持（讲义 + 精简笔记）**：`template.html` 面向完整课程讲义；`template-concise.html`（`body.mode-concise`）面向手写整理与复习提纲，内置紧凑页眉、多级竖线缩进大纲（`.outline` / `1°` / `1'` / `⇒`）、行尾/星标/双栏标注（`.anno` / `.star-note` / `.tag` / `.split-note`）与绑定 `soft-palette` 的内联 SVG 配图系统（`.svg-figure`）。
- **网页原生阅读增强**：左侧粘性目录支持桌面端收起与悬停展开、滚动高亮、交叉引用锚点跳转脉冲提示、圆点虚线速览时间线、KaTeX 长公式极细滚动条与边缘渐隐防溢出、`<details>` 原生可折叠自测题答案与打印样式表。

## 快速使用

将本仓库作为 Skill 导入支持 Agent Skills 的客户端，或在对话中直接提示：

> 用 `lecture-note-html-skill` 规范，把这份课程讲义生成一份阅读版 HTML 笔记页面。

也可以直接复制 `template.html` 或 `template-concise.html` 替换为自己的课程内容，在浏览器中打开即可阅读或打印。

## 致谢（Upstream Attribution）

本项目以 MIT 许可证开源，其视觉语言、配色体系与组件规范直接源自以下优秀开源项目，特此完整致谢：

- [`chenqianyu486-sys/dsh-zju-lecture-note`](https://github.com/chenqianyu486-sys/dsh-zju-lecture-note)（MIT）：本技能的直接上游。其阅读版 PDF 模板（`zju_lecture/handout_prelude.typ`）、自定义淡彩极简配色 `soft-palette`（`zju_lecture/prelude.typ`）以及排版与格式规范（`typography-spec.md`、`format-spec.md`、`style.md`）构成了本 HTML 规范的完整设计蓝本。
- [`@preview/scholia`](https://typst.app/universe/package/scholia)（MIT，© Eric Yang / 杨星宇，仓库 [`Eryc123Y/scholia`](https://github.com/Eryc123Y/scholia)）：`dsh-zju-lecture-note` 填空笔记的 Typst 排版引擎及浅色 `notes` 主题的视觉参考。同时致谢其设计启发来源 [`Polaris-Aeterna/loom-notes`](https://github.com/Polaris-Aeterna/loom-notes)。本项目与上述作者无隶属或背书关系，仅作指示性致谢。
- [`nzw806/zju-lecture-summerizer-`](https://github.com/nzw806/zju-lecture-summerizer-)（MIT）：`dsh-zju-lecture-note` 的原始改编上游，为课程知识总结的六段式结构与自测题流程奠定了基础。
- **开源字体与前端渲染组件**：
  - `STIX Two Text`、`LXGW WenKai`（霞鹜文楷，对应上游随包 `Notes Kai SC`）、`Noto Serif SC` / `Noto Sans`（对应上游随包 `Notes Serif SC`）与 `JetBrains Mono`（均采用 SIL Open Font License 1.1）。
  - `KaTeX`（MIT）：网页端 LaTeX 数学公式渲染引擎。

## 许可

本项目采用 [MIT License](LICENSE) 开源。
