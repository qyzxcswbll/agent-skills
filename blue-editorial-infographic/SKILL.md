---
name: blue-editorial-infographic
description: Create polished, readable, web-first Chinese articles, tutorials, explainers, and knowledge guides in the Blue Editorial Infographic style. Use when the user asks for infographic-style HTML, a visual article, a polished knowledge document, or wants to reuse the approved blue editorial layout with clear typography, navigation, cards, diagrams, and tables.
---

# Blue Editorial Infographic

Create a self-contained, web-first editorial infographic document using the approved visual language from the user's reference.

## When to use

Use this skill when the user asks to:
- turn notes, Markdown, transcripts, or technical documentation into a polished visual article;
- redesign an existing HTML article in this style;
- create a reusable tutorial, guide, explainer, product update, or knowledge handout;
- produce an HTML document intended for browser viewing or embedding in a document platform.

Do not use this style automatically for ordinary emails, short chat messages, code-only answers, spreadsheets, slide decks, or documents where a formal legal/academic layout is required.

## Core design identity

**Style name:** Blue Editorial Infographic  
**Chinese name:** 蓝色编辑式信息图  
**Positioning:** editorial knowledge document × infographic storytelling × technical documentation.

The result should feel like a premium digital field guide or editorial knowledge manual—not a slide deck, generic dashboard, or long unformatted blog post.

## Non-negotiable design principles

1. **Readable before decorative.** Use strong text contrast, comfortable type sizes, generous line-height, and whitespace.
2. **One idea per visual block.** Break dense content into cards, steps, tables, diagrams, or callouts without losing meaning.
3. **Editorial hierarchy.** Use a strong cover, clear section headings, concise summaries, and consistent chapter navigation.
4. **Visuals explain information.** Use diagrams and infographics to clarify relationships, not as decoration.
5. **Preserve source truth.** When transforming source material, preserve its facts, terminology, sequence, caveats, commands, figures, and uncertainty. Do not silently invent claims or replace source content with generic knowledge.
6. **Self-contained output.** Prefer one HTML file with inline CSS and embedded SVG. Avoid external CSS, JavaScript libraries, remote fonts, and unverified asset paths.
7. **Responsive by default.** The page must remain readable on desktop and mobile.
8. **No PDF-first compromise.** HTML is the primary deliverable unless the user explicitly requests another format.

## Visual system

See [references/design-system.md](references/design-system.md) for exact tokens and typography.

### Colour
- Primary: confident editorial blue.
- Cover: deep navy-to-blue gradient.
- Main text: dark navy / blue-black.
- Body text: dark slate with high contrast.
- Supporting colours: green, amber, purple, and restrained red for semantic emphasis.
- Card surfaces: white or very pale blue.
- Avoid low-contrast pale-grey body copy and excessive saturated colours.

### Typography
Use the approved readability baseline:
- Main body: approximately 15px desktop, 14–15px mobile.
- Body line-height: approximately 1.82–1.9.
- Section summary: approximately 16px desktop.
- Card body: approximately 13.5px.
- Table text: approximately 13px.
- Small labels and metadata may be 9–11px, but never use small text for essential information.
- Use a Chinese-capable system font stack; do not depend on a remote web font.

### Layout
- Desktop: optional sticky left-side table of contents and a central reading column.
- Mobile: convert the table of contents into a compact two-column or stacked navigation block; collapse multi-column cards to one column.
- Use a strong cover with title, subtitle, topic tags, and a restrained abstract visual.
- Use rounded white chapter panels with subtle borders and a narrow blue accent.
- Keep paragraph measure comfortable; avoid overly wide text lines.

### Components
Use only components that serve the content:
- Executive-summary cards
- Chapter / section cards
- Step-by-step flow
- Before/after or option comparison tables
- Prompt / command blocks
- Tip, warning, success, and caution callouts
- Checklists
- Embedded SVG diagrams
- Image figures with short captions

Do not force every component into every article.

## Content architecture

Choose a structure appropriate to the source. A common long-form structure is:
1. Cover
2. Executive summary / key takeaways
3. Contents / navigation
4. Context and problem
5. Core concepts
6. Method or workflow
7. Practical examples
8. Comparison / decision guide
9. Risks and caveats
10. Checklist / next actions
11. Sources or verification notes, when relevant

For source-driven tutorials, retain the original order when it is operationally important. For narrative explainers, reorganize only when meaning and chronology remain intact.

## Workflow

1. **Inspect the source.** Identify audience, purpose, factual claims, sequence, key terms, examples, tables, commands, and any missing assets.
2. **Create a content map.** Group the material into sections and decide which ideas benefit from cards, flows, diagrams, or tables.
3. **Draft the page hierarchy.** Write the cover title/subtitle, section titles, short summaries, and navigation labels.
4. **Design the infographic layer.** Convert relationships, comparisons, sequences, and decision rules into visual components. Do not turn nuanced prose into misleading oversimplifications.
5. **Generate a single-file HTML.** Inline CSS; embed SVG diagrams; avoid external dependencies. Keep text as real selectable HTML, not text baked into generated images.
6. **Apply the readability baseline.** Check contrast, font sizes, line-height, line length, spacing, and mobile collapse.
7. **Validate.** Check all anchors, navigation links, section IDs, table overflow, code wrapping/scrolling, missing images, and console-free operation where possible.
8. **Deliver.** Provide the HTML as the primary artifact. Provide a PDF only if explicitly requested or useful as an additional export.

## Source and asset handling

- Preserve all source content that matters to the user's request.
- Do not fabricate screenshots, statistics, logos, quotations, citations, or product UI.
- If a supplied HTML references external local assets (for example, a sibling SVG file), either embed the asset inline or clearly report the dependency. Prefer embedding when creating a portable file.
- If a supplied file includes images or diagrams, inspect and retain/recreate only what is supported by the source.
- If the source contains credentials, API keys, tokens, passwords, or private URLs, redact them in generated public-facing artifacts and warn the user. Never copy secrets into the skill example.
- Mark unverified claims or source transcription uncertainties explicitly.

## HTML implementation rules

- Use semantic elements: `header`, `main`, `nav`, `aside`, `section`, `figure`, `figcaption`, `table`, `footer`.
- Every navigable section must have a stable unique `id`.
- Use real anchor links for table-of-contents navigation.
- Avoid JavaScript unless it materially improves the experience. Navigation must remain usable without JavaScript.
- Do not use external CDN dependencies.
- Embed SVG diagrams directly in the HTML.
- Include responsive breakpoints for tablet and mobile.
- Add print styles only as a secondary convenience; do not compromise screen layout to optimize PDF.
- Ensure essential content is not hidden behind hover-only interactions.
- Do not rely on unsupported browser APIs or remote assets for core rendering.

## Quality gate

Before delivery, verify:

### Content
- [ ] Source meaning and important details are preserved.
- [ ] No unsupported facts, numbers, or claims were added.
- [ ] Important caveats and uncertainty remain visible.
- [ ] Headings accurately describe the content.

### Visual
- [ ] Cover is visually strong but not cluttered.
- [ ] Main text is dark and comfortably readable.
- [ ] Body text is about 14–15px or larger.
- [ ] Body line-height is about 1.8 or larger.
- [ ] Card and table text are not too small.
- [ ] Colour is consistent and semantic.
- [ ] Each page section has a clear focal point.

### Technical
- [ ] HTML is self-contained.
- [ ] No missing local image references.
- [ ] All navigation anchors resolve.
- [ ] Mobile layout does not overflow horizontally, except intentional code/table scrolling.
- [ ] HTML remains readable if JavaScript is disabled.
- [ ] File opens locally in a modern browser.

## Deliverable naming

Use a descriptive filename, for example:
- `topic-blue-editorial-infographic.html`
- `topic-blue-editorial-infographic-readable.html`

Keep the skill folder name exactly `blue-editorial-infographic`.