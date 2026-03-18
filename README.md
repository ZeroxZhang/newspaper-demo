# Newspaper Demonstration Skill / 报纸风格演示技能

[English](#english) | [中文](#chinese)

---

<a name="english"></a>
## 🗞️ Newspaper Demonstration Skill

This skill allows Trae to generate complete, self-contained HTML pages that simulate traditional newspaper layouts for demonstration purposes. It is perfect for creating retro-style reports, visualizing data in a unique format, or presenting summaries with a classic aesthetic.

### ✨ Key Features

*   **Vintage Layout**: Strictly adheres to a 4:3 aspect ratio with multi-column text layouts, mimicking real newspapers.
*   **Japanese Minimalist Style**: By default, it uses a "milky white" background with subtle paper textures, offering a clean, modern-retro look (not the typical yellowed old paper).
*   **Rich Visualizations**: Automatically generates charts (Line, Bar, Pie), flowcharts, and diagrams using pure HTML/CSS/SVG—no external images required.
*   **Self-Contained**: Outputs a single `.html` file with all CSS and scripts inlined, easy to share and view.

### 📦 Installation

1.  Create a `.trae/skills` directory in the root of your project if it doesn't exist.
2.  Inside `.trae/skills`, create a new folder named `newspaper-demonstration`.
3.  Place the `SKILL.md` file (and this `README.md`) into that folder.
4.  Restart or reload Trae to recognize the new skill.

### 🚀 How to Use

Simply ask Trae in natural language to generate a newspaper page. You can specify the **topic**, **style**, and **content details**.

#### Example Prompts:

1.  **Basic Usage**:
    > "Generate a newspaper page about the future of AI employment."
    > "Create a front page news about the latest climate change data."

2.  **Specific Styles**:
    > "Make a newspaper about 'Coffee Culture' in a strict black and white style."
    > "Generate a 'Cyberpunk' style newspaper page about 2077 technology trends."

3.  **Content Customization**:
    > "Create a newspaper layout for my project weekly report. The headline is 'Q1 Goals Achieved', and include a bar chart showing 150% growth."

### 🎨 Customization Options

You can instruct the skill to adjust:
*   **Color Palette**: Default is Japanese milky white, but you can ask for "Yellowed Old Paper", "Pure Black & White", or "Dark Mode".
*   **Fonts**: Uses "Noto Serif SC" by default for that classic serif look.
*   **Layout Density**: Ask for "High Density" (like WSJ) or "Low Density" (more whitespace, magazine style).

---

<a name="chinese"></a>
## 🗞️ 报纸风格演示技能 (Newspaper Demonstration Skill)

此技能赋予 Trae 生成完整的、独立的复古报纸风格 HTML 网页的能力，主要用于内容演示。它非常适合用于创建独特的报告展示、数据可视化页面，或者以一种经典美学的方式呈现内容摘要。

### ✨ 核心功能

*   **复古版式**：严格遵循 4:3 的黄金比例，采用经典的多栏排版，完美复刻传统报纸的视觉体验。
*   **日式朴素风格**：默认采用“乳白色”背景搭配细腻的纸张纹理，呈现出一种干净、现代的复古感（而非传统的陈旧黄纸）。
*   **丰富可视化**：自动生成各类图表（折线图、柱状图、饼图）、流程图和示意图，全部使用纯 HTML/CSS/SVG 实现，无需任何外部图片资源。
*   **单文件输出**：生成的 `.html` 文件包含所有样式和脚本，双击即可在任何浏览器中完美显示，便于分享。

### 📦 安装指南

1.  在项目根目录下创建 `.trae/skills` 文件夹（如果不存在）。
2.  在 `.trae/skills` 中新建一个名为 `newspaper-demonstration` 的文件夹。
3.  将 `SKILL.md` 文件（以及本 `README.md`）放入该文件夹中。
4.  重启或重新加载 Trae 以使技能生效。

### 🚀 如何使用

只需用自然语言告诉 Trae 你想生成什么主题的报纸。你可以指定**主题**、**风格**以及**具体内容**。

#### 指令示例：

1.  **基础用法**：
    > “帮我生成一份关于‘人工智能就业影响’的报纸头版。”
    > “做一个关于最新气候变化数据的报纸页面。”

2.  **指定风格**：
    > “生成一份关于‘咖啡文化’的报纸，要求使用纯黑白风格。”
    > “用‘赛博朋克’风格做一个 2077 年科技趋势的报纸页面。”

3.  **定制内容**：
    > “把我的项目周报做成报纸版式。头条是‘Q1 目标超额完成’，并在右侧加一个展示 150% 增长的柱状图。”

### 🎨 可定制选项

你可以指示技能调整以下内容：
*   **配色方案**：默认为日式乳白，但你可以要求“老旧黄纸风格”、“纯黑白风格”或“暗黑模式”。
*   **字体**：默认使用“思源宋体（Noto Serif SC）”以确保最佳的衬线体阅读体验。
*   **信息密度**：可以要求“高密度排版”（类似《华尔街日报》的数据密集型）或“低密度排版”（更多留白，类似杂志风格）。
