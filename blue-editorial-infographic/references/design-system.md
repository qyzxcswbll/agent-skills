# Blue Editorial Infographic — Design System

**Chinese name:** 蓝色编辑式信息图  
**Chinese description:** 将文章、教程、技术文档和 AI 资讯制作成清爽易读的网页式信息图。采用深蓝科技封面、清晰章节导航、较大字号、高对比正文、彩色信息卡片、流程图和对比表格，默认输出适合电脑与手机阅读的自包含 HTML。

![蓝色编辑式信息图参考图](https://raw.githubusercontent.com/qyzxcswbll/agent-skills/main/blue-editorial-infographic/references/reference.webp)

## Identity
- English: **Blue Editorial Infographic**
- Chinese: **蓝色编辑式信息图**
- Descriptor: editorial knowledge document × infographic storytelling × technical documentation.

## Colour tokens

| Token | Hex | Usage |
|---|---|---|
| Ink | `#15233B` | Main headings and deep text |
| Body | `#28384F` | Paragraph text |
| Muted | `#4C5D75` | Supporting body copy; do not fade essential text |
| Primary blue | `#2864E8` | Links, navigation, key accents |
| Deep blue | `#1744AD` | Cover and strong emphasis |
| Pale blue | `#EDF3FF` | Soft panels and navigation |
| Green | `#14856B` | Positive / successful / stable |
| Pale green | `#E9F8F2` | Success background |
| Amber | `#C78316` | Caution / attention |
| Pale amber | `#FFF6E6` | Warning background |
| Purple | `#7855C7` | Secondary category |
| Pale purple | `#F3EFFF` | Secondary category background |
| Red | `#D95757` | Error / danger only |
| Line | `#E0E8F3` | Borders and separators |
| Paper | `#F4F7FC` | Overall page background |
| Surface | `#FFFFFF` | Content cards |

Use one dominant blue, with green/amber/purple as semantic secondary colours. Red is reserved for danger or negative states. Do not use all colours equally.

## Typography baseline

| Element | Desktop | Mobile | Colour / weight |
|---|---:|---:|---|
| Cover title | 46–54px | 34–38px | White, 850–900 |
| Section title | 27–30px | 23–26px | `#15233B`, 800–900 |
| Section summary | 16px | 14–15px | `#4C5D75`, 500 |
| Body paragraph | 15px | 14–15px | `#28384F`, 400–500 |
| Card title | 14px | 14px | `#172B47`, 750–850 |
| Card body | 13–14px | 13–14px | `#43536B`, 400–500 |
| Table text | 13px | 12.5–13px | `#34465F` |
| Callout body | 13–14px | 13–14px | `#35465E` |
| Metadata | 9–11px | 9–10px | Muted; non-essential only |

Recommended body line-height: `1.82` to `1.9`. Avoid low-contrast grey body text. Use a Chinese-capable system stack such as:
`Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif`.

## Layout

### Desktop
- Maximum overall width: approximately 1320px.
- Left navigation: approximately 220–250px, sticky where supported.
- Main content: flexible reading column.
- Page padding: approximately 28px.
- Cover radius: 20–24px.
- Section card radius: 16–20px.
- Section padding: 34–42px.

### Mobile
- Single-column layout.
- Navigation becomes compact, stacked, or two-column.
- Cards collapse to one column.
- Flow diagrams become vertical.
- Tables and code may scroll horizontally inside their own containers.
- Page gutters: 12–16px.
- Keep body text at least 14px.

## Components
- Cover: dark navy / blue gradient, concise eyebrow, large title, subtitle, 2–4 topic pills, restrained abstract visual.
- Sidebar navigation: numbered anchors, active state optional; content remains accessible without JS.
- Section card: white surface, thin cool border, subtle shadow, narrow blue vertical accent.
- Summary card: numbered marker and concise takeaway.
- Flow: connected steps with arrows; vertical on mobile.
- Table: dark navy header, alternating pale rows, adequate cell padding.
- Callout: blue default; amber warning; green success; red danger.
- Checklist: two columns on desktop, one on mobile.
- Diagram: inline SVG with legible labels and a short caption.
- Code block: high-contrast dark navy surface, readable monospace text, horizontal scroll if needed.

## Spacing and density
- Prefer 12–18px component gaps.
- Paragraphs should be short but not artificially fragmented.
- Each section should have one clear focal point.
- Do not fill empty space with decorative widgets.
- Use no more than 3–4 semantic accent colours in one section.

## Accessibility and readability
- Contrast is more important than a muted aesthetic.
- Essential content must never be rendered in tiny metadata text.
- Use descriptive link labels and table headers.
- Do not encode meaning by colour alone.
- Respect reduced motion if adding transitions.
