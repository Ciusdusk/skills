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

Follow [style.md](references/style.md). Use [the palette reference](assets/palette-reference.png) for component and workflow diagrams, and [the sequence reference](assets/sequence-reference.png) for sequence diagrams. Draw the diagram as SVG.

Render and inspect the result for readability, alignment, spacing, and accurate connections. Verify every decision branch against the source. Re-render after any refinement, then export the matching final SVG and PNG. Save generated files outside the repository unless the user requests a permanent documentation asset. If rendering is unavailable, explain the limitation.

## Constraints

Represent only relationships supported by the source material. Do not invent components, dependencies, or behavior.

Keep the diagram focused and visually consistent. Do not publish it or modify external documents without explicit authorization.
