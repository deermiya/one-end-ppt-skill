# Dual Structural + Visual QA Checklist

Run this loop after building new slides or polishing an existing ugly `.pptx`.

## Layer 1: Deterministic Structural Audit (`inspect_slide_objects`)

- [ ] Zero `OUT_OF_BOUNDS` errors (every shape sits cleanly inside slide width/height).
- [ ] Zero `OVERLAP_COLLISION` errors between sibling text boxes, charts, tables, or images.
- [ ] Resolve `TEXT_OVERFLOW_RISK` warnings by cutting redundant words first, or expanding box height (never shrink body font below `11 pt`).
- [ ] Zero `TINY_FONT` warnings (`< 10 pt`).

## Layer 2: Visual Critique (`capture_slide_preview` PNG Inspection)

Inspect rendered PNGs with fresh eyes as a design director:

- [ ] **Action Title Scan**: Title states a clear takeaway and never wraps awkwardly onto 3 lines.
- [ ] **Whitespace >= 30%**: Generous breathing room around edges and between cards; no wall-of-text density.
- [ ] **Alignment Axes**: Sibling cards share identical top `y`, height `h`, and uniform horizontal gaps.
- [ ] **Chart Readability**: Data labels do not collide with bars, lines, or legends; series colors match the locked theme.
- [ ] **Template Integrity (Mode A)**: Company logo, footer, and slide number are never covered by newly added shapes.
- [ ] **Native Editability**: Quantitative visuals are real PowerPoint charts/tables, not flattened raster screenshots.

## Repair Budget

Fix concrete defects surgically with `update_shape` or `beautify_slide`, then re-run `capture_slide_preview` to verify. Cap repairs at 2 iterations per slide.
