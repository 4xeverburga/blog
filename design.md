# Design

Rules for diagrams and animated diagrams (Remotion videos, animated SVGs) used in articles.

## Layout: vertical symmetry

- Pick a horizontal centre line for the diagram (e.g. `y = 540` on a 1920x1080 canvas). Single
  nodes on the main flow (browser, shell, gateway…) sit **on** that line.
- A column of sibling nodes (replicas, pods, workers) is always **centred on that line**: with 2
  replicas they sit equally far above and below it, with 4 replicas the same, and so on. Never
  anchor a column at the top and grow it downward.
- Keep sibling rows evenly spaced (same centre-to-centre gap) whatever the count.
- When the number of nodes in a column changes mid-animation (e.g. canary replicas appear), first
  slide the existing nodes to their new symmetric positions, then show the new ones; when nodes
  leave, remove them first, then slide the rest back to centre. Links and moving packets follow
  the nodes' current positions.

## Motion: short, plain fades

- Fades are **short and linear**: about 4 frames at 30 fps (~130 ms) for a node appearing,
  disappearing, or being swapped, and for scene-to-scene transitions. Packets fade in/out in 2–3
  frames.
- No long, eased dissolves (12–15+ frames with ease-in-out on opacity): they make the animation
  look like a generic, soft "AI-generated" motion graphic.
- Easing (`ease-in-out`) is for movement only, never for opacity.
