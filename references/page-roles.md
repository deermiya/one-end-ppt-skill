# Page Roles & PPTForge `render_slide_spec` Blueprints (16:9 = 13.333 x 7.5 in)

All coordinates below assume standard widescreen 16:9 (`13.333 x 7.5` inches) with `0.6 in` outer horizontal margins and `0.35 in` top margin.

## Role 1: Executive KPI Hero + Supporting Chart

- **Use for**: Slide 2 (annual headline results).
- **Layout**: Top Action Title (`y=0.35`) + 3 equal KPI cards (`y=1.6, h=1.7, w=3.8`) + bottom left native column/line chart (`x=0.6, y=3.6, w=7.6, h=3.4`) + bottom right concise takeaway card or milestone table (`x=8.5, y=3.6, w=4.2, h=3.4`).

## Role 2: Before / After Contrast (2-Column Split)

- **Use for**: Core project impact, workflow transformation, old vs. new architecture.
- **Layout**: Left card (`x=0.6, y=1.65, w=5.85, h=5.2`, muted neutral fill `#F1F5F9`, slate accent `#64748B`) vs. Right card (`x=6.88, y=1.65, w=5.85, h=5.2`, crisp white fill `#FFFFFF`, primary accent `#2563EB`).

## Role 3: Native Data Deep-Dive (Chart Left + 3 Callouts Right)

- **Use for**: Revenue/traffic growth, quarterly breakdown, efficiency benchmarks.
- **Layout**: Left native chart (`x=0.6, y=1.65, w=7.8, h=5.2`) + Right stack of 3 insight cards (`x=8.7, w=4.0, h=1.55` at `y=1.65, 3.45, 5.25`).

## Role 4: 3-Pillar Capability / Reflection Grid

- **Use for**: Core capabilities built, lessons learned (Problem -> Root Cause -> Action), or 3 annual OKRs.
- **Layout**: 3 vertical cards (`w=3.8, h=5.1, y=1.7`) at `x=0.6`, `x=4.76`, `x=8.93`.

## Role 5: Quarterly Roadmap / Timeline (4 Columns)

- **Use for**: Next-year Q1-Q4 plan or annual milestones.
- **Layout**: Horizontal accent line (`x=0.6, y=2.1, w=12.1, h=0.04`) + 4 quarter badge pills (`w=1.2, h=0.45, y=1.88`) + 4 aligned content cards (`w=2.82, h=4.2, y=2.6`) at `x=0.6, 3.7, 6.8, 9.9`.

## Role 6: Structured Comparison Table

- **Use for**: Multi-project portfolio overview, resource allocation, vendor/tool evaluation.
- **Layout**: Full-width table (`x=0.6, y=1.65, w=12.1, h=4.8`, max 5 columns and 6 data rows) + single bottom takeaway callout strip (`x=0.6, y=6.65, w=12.1, h=0.5`).

## Sample `render_slide_spec` JSON (Role 1)

```json
{
  "background_color": "#F8FAFC",
  "title": "2026 核心指标全面超额达成，自动化交付效率提升 3.2 倍",
  "subtitle": "年度述职核心成果总览 | Q1-Q4 实测统计",
  "default_font": "Microsoft YaHei",
  "elements": [
    {
      "kind": "card",
      "name": "KPI_1",
      "rect": {"x": 0.6, "y": 1.6, "w": 3.8, "h": 1.7},
      "metric": "3.2x",
      "title": "单项目交付提速",
      "body": "平均周期从 4.5 天压至 1.4 天",
      "accent_color": "#2563EB"
    },
    {
      "kind": "chart",
      "name": "TrendChart",
      "rect": {"x": 0.6, "y": 3.6, "w": 7.6, "h": 3.4},
      "chart_type": "column_clustered",
      "title": "季度交付对比",
      "categories": ["Q1", "Q2", "Q3", "Q4"],
      "series": [
        {"name": "自动化交付", "values": [8, 15, 24, 38], "color": "#2563EB"}
      ]
    }
  ],
  "speaker_notes": "重点说明 Q4 提速来源于标准化模板与自动化自检闭环。"
}
```
