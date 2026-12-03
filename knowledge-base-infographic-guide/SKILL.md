---
name: knowledge-base-infographic-guide
description: Turn articles, tutorials, course notes, and operating guides into knowledge-base-style infographic HTML. Use a left folder-and-document tree, a right tutorial canvas, coloured chapter banners, numbered steps, mixed text and visuals, prompt panels, flow diagrams, comparison tables, and checklists. Preserve high information density with clear hierarchy and balanced pastel colours. Output self-contained responsive HTML.
metadata:
  display_name_zh: "知识库式彩色信息图教程"
  description_zh: "将文章、教程、课程笔记和操作手册制作成类似专业知识库的彩色信息图网页。采用左侧树形目录、右侧教程画布、彩色章节横幅、编号步骤、图文混排、Prompt 面板、流程图、对比表和检查清单。保留高信息密度与清晰层级，使用柔和但有辨识度的配色，默认输出自包含响应式 HTML。"
---

# Knowledge Base Infographic Guide

## Chinese Display Name
**知识库式彩色信息图教程**

## Chinese Description
将文章、教程、课程笔记和操作手册制作成类似专业知识库的彩色信息图网页。采用左侧树形目录、右侧教程画布、彩色章节横幅、编号步骤、图文混排、Prompt 面板、流程图、对比表和检查清单。保留高信息密度与清晰层级，使用柔和但有辨识度的配色，默认输出自包含响应式 HTML。

## Visual Reference

![知识库式彩色信息图教程参考图](https://raw.githubusercontent.com/qyzxcswbll/agent-skills/main/knowledge-base-infographic-guide/references/reference.webp)

Treat this image as the primary composition reference. Reproduce the knowledge-base hierarchy and tutorial canvas, not merely its colours or individual cards.

## When to Use

Use for AI tool tutorials, software walkthroughs, course notes, structured learning materials, operating guides, practical playbooks, workflow documentation, and long-form knowledge pages that benefit from a left navigation tree and right reading canvas.

Do not use for short messages, ordinary email, slide decks, or content where a magazine or dark technical style is explicitly preferred.

## Design Identity

Knowledge-base navigation × tutorial canvas × colourful infographic × practical handbook.

The page should feel like a designed online knowledge base:
- a visible blue document frame and top bar;
- a left folder/document tree;
- a continuous tutorial canvas on the right;
- large chapter banners and numbered lesson strips;
- mixed diagrams, screenshots, prompts, tables, callouts, and checklists.

Do not turn the entire page into disconnected dashboard cards.

## Core Principles

1. Knowledge hierarchy first: the left navigation is a folder/document tree, not generic tabs.
2. Tutorial canvas over dashboard: the right side reads as a continuous guided document.
3. Colourful, not harsh: retain recognisable blue, orange, green, purple, pink, and cyan accents with soft large surfaces.
4. Centre all number badges with fixed dimensions, Flex alignment, and line-height: 1.
5. Keep high information density orderly through chapter banners, numbered steps, and whitespace.
6. Mix text and visuals according to the content.
7. Preserve source facts, steps, terms, commands, data, order, and caveats. Label derived examples.
8. Prefer self-contained HTML with inline CSS and embedded SVG.
9. Keep the tree on desktop; compress it into compact mobile navigation.

## Workflow

1. Read the complete source and extract titles, sections, steps, data, images, prompts, tables, and limitations.
2. Map every left-navigation item to a real section anchor.
3. Group material into a small number of major chapters while preserving meaningful subsections.
4. Choose suitable step strips, pastel cards, diagrams, prompt panels, tables, or checklists.
5. Build real HTML text and embed SVG where appropriate.
6. Apply the balanced palette: retain accent strength while keeping large surfaces soft.
7. Verify centred number badges, complete anchors, readable density, and mobile overflow.
8. Deliver self-contained HTML and label derived examples.

## Visual System

See references/design-system.md.
- Primary blue identifies the frame, navigation, and document.
- Chapter accents may use blue, orange, green, purple, pink, and cyan.
- Large surfaces use soft pastel fills; small accents remain recognisable.
- Body text uses dark readable colours.
- Tables use pale-blue headers and subtle alternating rows.
- Number badges are centred horizontally and vertically.
- Avoid washed-out colours and large high-saturation panels.

## HTML Rules

Use semantic HTML, unique stable section IDs, real anchor links, inline CSS, embedded SVG, and responsive breakpoints. Navigation must work without JavaScript. Wide tables scroll inside their own containers. Cards, checklists, and flows collapse on mobile. Keep text selectable and searchable.

## Quality Gate

- [ ] Source chapters, facts, steps, terms, and data are preserved.
- [ ] No unsupported claims are added.
- [ ] Derived examples are labelled.
- [ ] Navigation labels match section headings.
- [ ] Left side clearly reads as a folder/document tree.
- [ ] Right side reads as a continuous tutorial canvas.
- [ ] Chapter banners and numbered lessons have clear hierarchy.
- [ ] Accent colours remain recognisable without harsh large surfaces.
- [ ] Number badges are precisely centred.
- [ ] HTML is self-contained, anchor-complete, and mobile-readable.
