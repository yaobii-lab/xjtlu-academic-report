<p align="center">简体中文 / <a href="README.en.md">English</a></p>

# XJTLU Academic Report

<p align="center">让 AI 帮西浦同学整理、排版或润色 <code>.docx</code> 课程报告时，直接产出干净、克制、像真人学生交稿的 Word 文档。</p>

<p align="center"><a href="#quick-start">快速开始</a> · <a href="#four-traps">踩平的 4 个高频坑</a> · <a href="#defaults">默认格式与核对</a> · <a href="SKILL.md">SKILL.md</a></p>

把这个 Skill 交给 WorkBuddy、Claude Code、Codex、Cursor、Antigravity 等 AI Agent 后，它生成或修改英文课程报告时，不再吐出默认蓝色的 Word 主题标题、靠空行凑出来的假居中封面、大段聊天机器人套话和挤成一团的表格，而是优先照着 Assignment Brief，按西交利物浦大学（XJTLU）常见的英文作业排版习惯交稿。

<a id="four-traps"></a>

## 踩平的 4 个高频坑

1. **默认 Word 蓝标题（含 `Heading 1 Char` 联动样式坑）**
   用 `python-docx` 只改段落样式时，Word 打开往往还是蓝色——因为 `Title Char`、`Subtitle Char`、`Heading 1 Char`、`Heading 2 Char` 这些联动字符样式还挂着主题色。技能要求把段落样式和联动字符样式一并设为纯黑，去掉下划线和装饰横线。
2. **靠敲空行凑出来的假居中封面**
   连敲十几个回车凑居中，换台电脑或微调字号就会跑偏。技能要求把封面设为独立第一节，用 OOXML 分节垂直居中（`vAlign`），正文从第二节顶部开始。
3. **一眼看出是 AI 写的聊天机器人套话**
   避开 `"This highlights the importance of..."`、`"In conclusion, this problem demonstrates..."`、`"The algorithm efficiently leverages..."` 这类空泛升华，清掉正文里残留的 `"Here is..."` 和满屏 `"Therefore"`，也不在题目没要求时硬塞 Abstract / Conclusion。
4. **交稿前漏掉版式与数值核对**
   写完 `.docx` 后不是直接结束：先回读文件核对页边距、字号、行距、页码与表格可读性，尽量渲染预览首页和密集表格页；涉及数学或数据结构题目时，复算高风险中间表，并单独列出题目未明说的假设（例如 BST 删除规则、哈希探测公式）。

<a id="quick-start"></a>

## 快速开始

### 1. 安装 Skill

把[仓库链接](https://github.com/yaobii-lab/xjtlu-academic-report)直接发给你的 Agent（WorkBuddy、Claude Code、Codex、Cursor、Antigravity 等），让它安装并读取 [SKILL.md](SKILL.md)。

也可以用命令行安装：

```bash
npx skills add yaobii-lab/xjtlu-academic-report -g
```

### 2. 直接发一条任务

创建或整理新报告：

> 按这份 Assignment Brief，把我的实验记录整理成西浦格式的 Word 报告（`.docx`），去掉 AI 套话和默认蓝标题。

检查或返修已有报告：

> 帮我检查这份 `.docx` 课程报告的排版、蓝标题、封面居中、表格可读性和 AI 套话，并列出推导里还没写明的假设。

如果环境里已经装了 `doc`（`.docx` 读写与渲染）或 `humanizer`（文本去 AI 味），Agent 可以顺手配合使用；没装也能独立生效。

<a id="defaults"></a>

## 默认格式与核对范围

Assignment Brief 里写了明确格式时，一律先按 Brief 走；没写明时采用以下默认设置：

| 项目 | 默认约定 |
| --- | --- |
| 文件与语言 | `.docx`，英文 |
| 页面与正文 | 四周 3 cm 页边距；Times New Roman，11 pt，1.5 倍行距；简洁页脚页码 |
| 标题与封面 | 纯黑加粗无装饰线；首页独立分节上下左右居中 |
| 表格与代码 | 仅在提升清晰度时建表，黑灰细框不挤词；代码/伪代码用 10 pt 等宽字体、单倍行距 |
| 题集与算法结构 | 紧跟题号，先给方法再给答案；算法题分清伪代码、正确性与时间复杂度 |

完整规则、反模板清单和交付前核对项见 [SKILL.md](SKILL.md)。

具体课程的 Assignment Brief 与学校学术规范始终优先于本技能的默认设置。

## License

[MIT](LICENSE) · 非西交利物浦大学官方项目。
