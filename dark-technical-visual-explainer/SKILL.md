---
name: dark-technical-visual-explainer
description: Create professional, readable dark-mode technical explainers for system architecture, AI workflows, engineering concepts, and complex mechanisms. Use a soft charcoal-blue canvas, muted cyan accents, clear navigation, structured cards, diagrams, and tables. Avoid neon glare and excessive glow. Output self-contained responsive HTML.
metadata:
  display_name_zh: "深色技术可视化图解"
  description_zh: "将技术教程、系统架构、AI 工作流、技术原理和复杂机制制作成专业易读的深色网页图解。采用柔和深灰蓝背景、低饱和青蓝强调色、清晰章节导航、结构化信息卡片、流程图和表格，避免刺眼荧光色与强发光效果，默认输出适合长时间阅读的自包含响应式 HTML。"
---

# Dark Technical Visual Explainer

## Chinese Display Name
**深色技术可视化图解**

## Chinese Description
将技术教程、系统架构、AI 工作流、技术原理和复杂机制制作成专业易读的深色网页图解。采用柔和深灰蓝背景、低饱和青蓝强调色、清晰章节导航、结构化信息卡片、流程图和表格，避免刺眼荧光色与强发光效果，默认输出适合长时间阅读的自包含响应式 HTML。

## Visual Reference

![深色技术可视化图解参考图](https://raw.githubusercontent.com/qyzxcswbll/agent-skills/main/dark-technical-visual-explainer/references/reference.webp)

Treat this image as the approved visual direction. Preserve the calm dark palette, restrained cyan accents, and readable panel hierarchy.

## When to Use

Use for system architecture, service topology, AI agent workflows, message-processing chains, engineering concepts, technical mechanisms, deployment guides, developer documentation, and operations runbooks.

Do not use for ordinary email, short messages, code-only answers, formal legal documents, or tasks where a light editorial style is explicitly preferred.

## Design Identity

Dark technical documentation × visual explanation × readable long-form guide. This is a calm technical reading environment, not a neon cyberpunk interface or a high-glow gaming HUD.

## Core Principles

1. Readability first: avoid pure-black backgrounds and harsh white-on-black contrast.
2. Restrained accents: muted cyan is primary; sage green, soft amber, and low-saturation purple are secondary.
3. Soft tables: use dark blue-grey headers and related row surfaces; avoid large white cells.
4. Clear hierarchy: distinguish cover, headings, summaries, body copy, cards, and callouts.
5. Diagram-first when useful: visualise processes, relationships, stages, decisions, and states.
6. Preserve source facts, terminology, numbers, commands, steps, caveats, and uncertainty.
7. Build self-contained HTML with inline CSS and embedded SVG.
8. Use a desktop sidebar and reading column; collapse to one column on mobile.

## Visual System

See references/design-system.md.
- Soft charcoal-blue background, not pure black.
- Panels one level lighter than the page background.
- Light-grey body text with sufficient contrast.
- Muted cyan primary accent; sage, amber, and low-saturation purple as secondary accents.
- Subtle borders and restrained shadows.
- Dark table headers and gentle alternating row surfaces.
- No neon glow, bright blue outlines, or stacked luminous shadows.

## Recommended Structure

Cover, executive summary, contents, context, architecture or mechanism, workflow, practical example, comparison, risks, checklist, and summary. Use only sections supported by the source.

## Workflow

1. Inspect the source and extract actual facts, sequence, terminology, commands, figures, diagrams, and limitations.
2. Map content into sections.
3. Identify relationships that benefit from architecture diagrams, flow diagrams, tables, or cards.
4. Build self-contained HTML with selectable text and embedded SVG.
5. Apply the soft dark palette and readable typography.
6. Check desktop/mobile layout, contrast, tables, anchors, and horizontal overflow.
7. Deliver HTML and label any derived examples.

## HTML Rules

Use semantic HTML, stable section IDs, real anchor links, inline CSS, embedded SVG, and responsive breakpoints. Navigation must work without JavaScript. Wide tables and code blocks may scroll inside their own containers. Collapse cards and flows on mobile. Do not hide essential information behind hover interactions.

## Quality Gate

- [ ] Source facts, terminology, commands, and sequence are preserved.
- [ ] No unsupported claims or metrics are added.
- [ ] Background is dark but not harsh.
- [ ] Body text is readable and sufficiently contrasted.
- [ ] Cyan accents are muted, not fluorescent.
- [ ] Table rows do not flash white.
- [ ] Borders and shadows are restrained.
- [ ] HTML is self-contained and mobile-readable.
