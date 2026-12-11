---
name: one-end-ppt-skill
description: Build high-impact, editable year-end summary, annual review, and workplace report presentations (.pptx) by orchestrating PPTForge MCP or any compatible PPTX engine. Use when the user asks to make a year-end summary PPT (年终总结PPT, 述职PPT, 年度汇报, 工作总结, Q4复盘), polish an ugly existing PPT, or turn weekly reports, notes, and Excel tables into native PowerPoint slides that strictly follow a company template.
---

# one-end-ppt-skill

`one-end-ppt-skill` is a standalone presentation strategy, visual design, and QA skill focused on year-end summaries, annual reviews, and executive briefings. It stays decoupled from the rendering backend: pair it with **PPTForge MCP** for native PowerPoint control (company template inheritance, live Windows PowerPoint sync, native Excel-backed charts, and slide-screenshot QA), or any compatible PPTX tool.

## When to Use

- Turning scattered weekly reports, project docs, or Excel KPI sheets into a crisp year-end summary or promotion review deck.
- Adapting content strictly into a company-mandated `.pptx` master template without breaking brand fonts, logos, or theme colors.
- Polishing, restructuring, or fixing layout defects on an existing ugly `.pptx` file in place instead of regenerating from scratch.

## Core Workflow (6 Phases)

### Phase 1: Mode Detection & Material Intake

Identify which mode the user needs before touching any slide:

- **Mode A - Template-Locked Build (Default for Corporate Reviews)**: User supplies a company `.pptx` template. Call `inspect_template` first and lock onto its Slide Masters, Layouts, Theme colors, and Theme fonts.
- **Mode B - Fresh Executive Build**: No company template provided. Pick one design token pack from [Design Tokens](references/design-tokens.md) (Swiss Executive, Warm Editorial, or Tech Slate).
- **Mode C - Ugly PPT Rescue (In-Place Polish)**: User supplies an existing messy `.pptx`. Call `get_deck_structure` and `inspect_slide_objects` slide by slide, then fix via `update_shape` and `beautify_slide` rather than rebuilding from zero.

Collect raw inputs (weekly reports, metrics, Excel data, target audience, page budget). Never invent numbers, project names, or KPIs; mark missing metrics with concise placeholders such as `[待补充数据]`.

### Phase 2: Ghost Deck Outline (Mandatory Gate)

Read [Narrative Playbook](references/narrative-playbook.md) and draft a slide-by-slide outline before calling `render_slide_spec`:

1. Assign every slide a **Page Role** from [Page Roles](references/page-roles.md).
2. Write an **Action Title** (a complete conclusion sentence with a number or clear takeaway, never a vague label like "工作总结" or "数据分析").
3. Run the **Ghost Deck Test**: read only the slide titles in sequence. They must form a complete, persuasive executive story from headline achievement to next-year plan.
4. For decks over 8 slides (or when key metrics are missing), confirm the outline with the user before building.

### Phase 3: Style & Template Lock

- In **Mode A**, inherit the template's `clrScheme` (`dk1`, `lt1`, `accent1`, `accent2`) and `fontScheme` returned by `inspect_template`. Leave `background_color` unset on `render_slide_spec` so master backgrounds and logos stay intact.
- In **Mode B**, apply exactly one token pack from [Design Tokens](references/design-tokens.md): 1 dominant neutral surface, 1 primary ink, 1 primary accent, and at most 1 secondary highlight.
- For cover visuals or conceptual hero illustrations, optionally generate clean text-free artwork via an image tool, while keeping all body copy, tables, and charts 100% native and editable in PowerPoint.

### Phase 4: Slide-by-Slide Native Construction

Call `open_or_create_deck` (enabling `live_sync=true` on Windows when the user wants real-time visible drawing in PowerPoint), then build each slide with `render_slide_spec`:

- Enforce **30%+ whitespace** and a **single primary focal point** per slide.
- Keep body copy concise (max 3-5 short bullets or 2-4 scannable cards per slide; never paste raw paragraphs from weekly reports).
- Always render quantitative trends and comparisons using **native PowerPoint charts** (`kind: "chart"` or `add_native_chart`) so reviewers can click "Edit Data" directly inside PowerPoint.
- Add concise talking points to `speaker_notes` so the presenter knows what to say without crowding the slide.

### Phase 5: Dual Structural + Visual QA Loop

Read [QA Checklist](references/qa-checklist.md) and verify every built or edited slide before final delivery:

1. **Structural Audit**: Inspect `audit_issues` returned by `render_slide_spec` / `inspect_slide_objects`. Zero `error` items (`OUT_OF_BOUNDS`, `OVERLAP_COLLISION`) are allowed.
2. **Visual Inspection**: Call `capture_slide_preview` on the cover, every chart/table slide, and any flagged slide. Inspect the rendered PNGs directly for alignment, text wrapping, contrast, and breathing room.
3. **Surgical Repair**: Fix defects using `update_shape` or `beautify_slide`, then re-capture to confirm (cap at 2 repair rounds per slide).

### Phase 6: Save & Handoff

Call `save_deck` with a clear filename (never silently overwrite the user's original company template; save to a new output path). Summarize the deck structure, list any `[待补充数据]` placeholders to fill, and confirm all charts and text are natively editable.

## Gotchas

- Never use vague one-word slide titles ("项目介绍", "成果展示"). Every title must carry a conclusion.
- Never fake charts as static screenshots when real numbers exist; native PowerPoint charts are the core advantage over HTML/image PPT tools.
- Never overwrite the user's source template `.pptx`; always pass `template_path` and a separate `file_path` to `open_or_create_deck`.
- Do not cram more than 4 KPI cards or 6 table rows onto a single 16:9 slide; split into two focused slides instead of shrinking font sizes below 11pt.
