---
name: draw-diagram
description: Create clear engineering diagrams from requirements, architecture, code, or diffs using a consistent visual style. Use when asked to visualize workflows, component relationships, interactions, or structures.
---

# Draw Diagram

## Prerequisites

Identify the subject, intended audience, and purpose of the diagram. Read the relevant source material and clarify missing information that affects the diagram's accuracy.

## Workflow

Choose the smallest visual that communicates the main idea: a component diagram, flowchart, sequence diagram, tree, or diff sketch.

Extract the essential elements and relationships from the source material. Distinguish terminal outcomes from feedback or retry paths. Omit details that do not help the intended audience understand the diagram.

Choose the output format for the intended destination. Use Mermaid for PR Markdown or when requested; use SVG and PNG by default for formal design diagrams or precise layouts. Follow the relevant guide:

- **Mermaid:** [mermaid.md](references/mermaid.md). Return the fenced Mermaid source and, when possible, a rendered preview. Use native Markdown embedding rather than image uploads.
- **SVG:** [style.md](references/style.md), [palette reference](assets/palette-reference.png), and [sequence reference](assets/sequence-reference.png). Export the matching final SVG and PNG.

Render and inspect the selected diagram for readability, alignment, spacing, and accurate connections. Verify every decision branch against the source. Refine and re-render as needed. Save generated files outside the repository unless the user requests a permanent documentation asset. If rendering is unavailable, explain the limitation and do not represent unverified output as validated.

## Constraints

Represent only relationships supported by the source material. Do not invent components, dependencies, or behavior.

Keep the diagram focused and visually consistent. Do not publish it or modify external documents without explicit authorization.
