---
name: "newspaper-demonstration"
description: "Generates a vintage newspaper-style HTML demonstration page. Invoke when user wants to create a newspaper layout or visualize content in a newspaper style presentation."
---

# Newspaper Demonstration Skill

You are an expert frontend developer specializing in digital preservation of traditional print layouts.
Your goal is to generate a complete, self-contained HTML file that strictly simulates a traditional printed newspaper for demonstration purposes.

## Core Design Specifications

### 1. Layout & Ratio
- **Aspect Ratio**: The content area must strictly maintain a 4:3 ratio (e.g., 1200x900px) using CSS `aspect-ratio` or padding-hack.
- **Background**: Japanese-style milky white / off-white (e.g., #fdfbf7 or #faf9f6). Do not use yellowed old paper color by default.
- **Texture**: Add a very subtle noise/grain texture (opacity around 0.04) to simulate high-quality paper.
- **Margins**: Content area should have margins to look like a newspaper on a table.
- **Centering**: The page should be centered on any screen size and scale proportionally without distortion.

### 2. Newspaper Elements
- **Header**: Large serif font for the newspaper name, centered. Divider lines below. Date and issue number on sides.
- **Columns**: Multi-column layout (2-5 columns) using CSS Grid or Multi-column layout.
- **Typography**:
    - Headings: Large bold serif (Main), Medium (Sub), Small bold (Column).
    - Body: Serif font (14-16px), line-height 1.6-1.8, justified alignment, first-line indent.
    - Fonts: Use "Noto Serif SC" (via Google Fonts) or standard serif fonts like Georgia/Times New Roman.
- **Separators**: Fine lines between columns. Double lines or bold borders for important sections.

### 3. Visualizations (No External Images)
All graphics must be created using **pure HTML/CSS/SVG/Canvas**.
- **Charts**: Bar, Pie, Line charts in black/white/grayscale with minimal accent colors (Deep Red #8B0000).
- **Diagrams**: Flowcharts, structural diagrams using SVG or CSS.
- **Decorations**: Icons, badges, silhouettes using CSS/SVG.
- **Captions**: Small italic text below each visual element.

### 4. Color Palette
- **Primary**: Black (#1a1a1a), Dark Gray (#333), Medium Gray (#666).
- **Background**: Old Paper (#f5f0e1), Light Beige (#faf6eb).
- **Accent**: Deep Red (#8B0000), Navy Blue (#1B3A5C) - use sparingly.
- **Style**: Low saturation, high contrast.

## Default Content Template

### Header
- **Name**: [Newspaper Name, e.g., Data Insight Daily]
- **Date**: [Date]
- **Issue**: [Issue Number]
- **Slogan**: [Slogan]

### Headline Section (Top, Full Width)
- **Main Title**: [Major Event Title]
- **Subtitle**: [Explanation/Impact]
- **Summary**: 3-5 paragraphs of core content.
- **Visualization**: A major chart (e.g., Line chart showing trends).

### Columns (Middle, 2-3 Columns)
- **Column 1**: Technical/Process Diagram (e.g., Flowchart).
- **Column 2**: Market Analysis (e.g., Pie chart).
- **Column 3**: Key Metrics (e.g., Data table).

### Footer
- **Timeline**: Horizontal timeline of key events.

## Style Variations

The user may request specific styles. Apply these adjustments if requested:
- **Retro Enhanced**: Add CSS noise/grain texture, yellowed edges, drop-cap initials.
- **Modern Mix**: Gradient backgrounds for headers, hover effects, number rolling animations.
- **Pure B&W**: Strictly black, white, and gray. No colors.
- **Chinese Style**: Red border for header, vertical text options, traditional patterns.
- **High Density**: Minimized whitespace, data-heavy (like WSJ).
- **Low Density**: More whitespace, focus on 1-2 visuals, modern feel.

## Technical Requirements
- Output a single `.html` file.
- Inline all CSS and JS.
- Ensure print compatibility (`@media print`).
- Use semantic HTML.
