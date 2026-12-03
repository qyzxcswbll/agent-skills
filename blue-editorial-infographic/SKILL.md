---
name: blue-editorial-infographic
description: Create polished, readable, web-first Chinese articles, tutorials, explainers, and knowledge guides. Use a confident blue editorial identity, strong typography, clear navigation, structured cards, diagrams, and comparison tables. Output self-contained responsive HTML by default.
metadata:
  display_name_zh: "蓝色编辑式信息图"
  description_zh: "将文章、教程、技术文档和 AI 资讯制作成清爽易读的网页式信息图。采用深蓝科技封面、清晰章节导航、较大字号、高对比正文、彩色信息卡片、流程图和对比表格，默认输出适合电脑与手机阅读的自包含 HTML。"
---

# Blue Editorial Infographic

## Chinese Display Name
**蓝色编辑式信息图**

## Chinese Description
将文章、教程、技术文档和 AI 资讯制作成清爽易读的网页式信息图。采用深蓝科技封面、清晰章节导航、较大字号、高对比正文、彩色信息卡片、流程图和对比表格，默认输出适合电脑与手机阅读的自包含 HTML。

## Visual Reference

![蓝色编辑式信息图参考图](https://raw.githubusercontent.com/qyzxcswbll/agent-skills/main/blue-editorial-infographic/references/reference.webp)

Treat this image as the approved visual direction. Match its hierarchy, colour balance, reading rhythm, and component language; do not copy the sample article content.

## When to Use

Use this skill to turn notes, Markdown, transcripts, or technical documentation into polished visual articles; redesign existing HTML; create tutorials, guides, explainers, product updates, or knowledge handouts; and produce HTML for browser viewing or document-platform embedding.

Do not use it automatically for ordinary emails, short chat messages, code-only answers, spreadsheets, slide decks, or formal legal/academic documents.

## Design Identity

Editorial knowledge document × infographic storytelling × technical documentation. The result should feel like a premium digital field guide, not a slide deck or generic dashboard.

## Principles

1. Readability before decoration: strong contrast, comfortable type sizes, generous line-height, and whitespace.
2. One idea per visual block: use cards, steps, tables, diagrams, or callouts without losing meaning.
3. Editorial hierarchy: strong cover, clear headings, concise summaries, and consistent navigation.
4. Visuals explain information; they are not decoration.
5. Preserve source facts, terminology, sequence, caveats, commands, figures, and uncertainty.
6. Prefer one self-contained HTML file with inline CSS and embedded SVG.
7. Make desktop and mobile layouts readable.
8. HTML is the primary deliverable unless another format is requested.

## Visual System

See references/design-system.md.
- Confident editorial blue and a deep navy-to-blue cover.
- Dark navy headings and high-contrast slate body text.
- White or very pale blue card surfaces.
- Green, amber, purple, and restrained red as semantic secondary colours.
- Avoid pale-grey low-contrast body copy and excessive saturation.

## Typography and Layout

- Body: about 15px desktop and 14–15px mobile.
- Body line-height: 1.82–1.9.
- Section summaries: about 16px desktop.
- Card body: about 13.5px; tables about 13px.
- Desktop may use sticky left navigation and a central reading column.
- Mobile navigation becomes compact; cards collapse to one column.
- Use comfortable paragraph widths and generous whitespace.

## Components

Use only components that serve the content: cover, executive summary, section cards, step flows, comparison tables, prompt/command blocks, callouts, checklists, embedded SVG, and captioned images.

## Workflow

1. Inspect the source and identify audience, purpose, facts, sequence, key terms, examples, tables, commands, and missing assets.
2. Create a content map.
3. Draft the cover, section hierarchy, summaries, and navigation.
4. Convert relationships, comparisons, sequences, and decision rules into visual components without oversimplifying nuance.
5. Generate self-contained HTML with selectable text and embedded SVG.
6. Apply the readability baseline.
7. Validate anchors, section IDs, table overflow, code wrapping, missing images, and mobile behaviour.
8. Deliver HTML as the primary artifact.

## Source and Asset Handling

Preserve source content. Do not fabricate screenshots, statistics, logos, quotations, citations, or product UI. Embed supplied local assets or clearly report dependencies. Redact credentials and secrets from public-facing outputs. Mark unverified claims or transcription uncertainty.

## HTML Rules

Use semantic HTML, stable section IDs, real anchor links, responsive breakpoints, inline CSS, and embedded SVG. Navigation must work without JavaScript. Avoid external CDNs, remote fonts, and hover-only essential content.

## Quality Gate

- [ ] Source meaning and important details are preserved.
- [ ] No unsupported facts or metrics were added.
- [ ] Main text is dark and comfortably readable.
- [ ] Body text is approximately 14–15px or larger.
- [ ] Line-height is about 1.8 or larger.
- [ ] Colours are consistent and semantic.
- [ ] HTML is self-contained and responsive.
- [ ] All navigation anchors resolve.
