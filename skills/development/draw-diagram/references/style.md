# PRTS Diagram Style

## Visual Language

Use a white canvas (#FFFFFF), dark neutral text (#333333), light pastel fills, thin borders, and gray arrows (#A1A29F). Use a clean sans-serif font explicitly declared in the SVG.

| Role | Fill | Border | Text |
|---|---|---|---|
| Input / Output / External participant | #FBF0ED | #EDB4A4 | #BC5033 |
| Core processing / LLM | #EFF5EA | #BDD8A7 | #5B9235 |
| Tool / Supporting component / Control | #F3F2F9 | #B7ACD9 | #6955AA |

Use orange pill-shaped endpoints and simple rectangular green or purple nodes with square or subtly rounded corners. Keep labels short and use the table's role-specific text color for node titles; reserve dark neutral text for headings and connection labels.

## Layout

Include only one descriptive title and the actual diagram. Do not add subtitles, badges, legends, takeaway banners, decorative panels, or repeated explanations. Include labels on nodes and connections only when they clarify the behavior. Put Yes/No or other outcome labels only on branches from actual decisions. Prefer a compact left-to-right arrangement for flows, with branches and loops clearly separated; use curved connectors when they make feedback easier to follow. Thin solid gray arrows show movement, and dashed gray lines indicate conditional, optional, or feedback connections where their meaning is labeled. Do not use a dashed line merely because an arrow goes backward.

At about 1200 px width, keep node labels around 18–22 px and connection labels around 16–18 px. Fit the canvas to its content with balanced margins, no overlapping labels, crossing arrows, or exaggerated whitespace.

## Sequence Diagrams

Use the [sequence reference](../assets/sequence-reference.png) for layout, but retain the shared PRTS palette above. Arrange participant headers in a single horizontal row with thin, continuous vertical lifelines; time flows downward. Repeat participant headers at the bottom only when the diagram is long enough to benefit from them. Draw horizontal directional message arrows with concise labels and use compact self-arrows for actual self-actions.

For iterative or parallel work, use a restrained, lightly tinted rounded region spanning just the involved participants, with a short label integrated into its top border. Keep lifelines visible through the region and align all message endpoints with their lifelines. Layer the region label above the lifelines so no line crosses its text, and place self-action labels beside or above their arrows without overlap. Show continuation or exit conditions only when they are necessary to understand the interaction. Avoid separate legends or explanatory panels.

## Export

Use SVG text and vector shapes. Render and inspect the diagram at its intended display size, then export a matching PNG without unnecessary blank margins.
