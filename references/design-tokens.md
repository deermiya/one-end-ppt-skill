# Design Tokens & Visual Rules

## Mode A: Strict Company Template Inheritance (Always First Priority)

When the user provides a company `.pptx` template:

1. Run `inspect_template` and read `masters[0].theme.colors` and `masters[0].theme.fonts`.
2. Map roles directly:
   - Primary heading & ink: `dk1` (fallback `#0F172A`)
   - Slide canvas: inherit master background (omit `background_color` in `render_slide_spec`)
   - Primary accent (KPI metrics, primary chart series, card accent bars): `accent1`
   - Secondary accent (comparison series, badges): `accent2`
   - Font family: `minor.east_asian` or `major.east_asian` (fallback `Microsoft YaHei` on Windows / `PingFang SC` on macOS / `Noto Sans CJK SC` on Linux)
3. Respect logo & footer zones reported by layout placeholders. Keep `y >= 1.45 in` for body content and `y + h <= 7.05 in` if the master has a footer.

## Mode B: Built-In Executive Token Packs (When No Company Template Is Given)

### Pack 1: Swiss Executive (Default for Tech, R&D, Operations)

- Background: `#F8FAFC` (crisp light slate)
- Card Surface: `#FFFFFF` with `#E2E8F0` border
- Primary Ink: `#0F172A` | Secondary Ink: `#475569`
- Primary Accent: `#2563EB` (International Klein/Cobalt Blue)
- Secondary Accent: `#10B981` (Positive growth) | Alert Accent: `#F59E0B`

### Pack 2: Warm Editorial (Consulting, Brand, Content & Creator Reviews)

- Background: `#FAF8F5` (warm paper)
- Card Surface: `#FFFFFF` with `#E7E5E4` border
- Primary Ink: `#1C1917` | Secondary Ink: `#57534E`
- Primary Accent: `#B45309` (burnt amber) | Secondary Accent: `#0F766E` (deep teal)

### Pack 3: Tech Slate Dark (Keynotes, Engineering Launches, Demos)

- Background: `#0F172A` (deep navy slate)
- Card Surface: `#1E293B` with `#334155` border
- Primary Ink: `#F8FAFC` | Secondary Ink: `#CBD5E1`
- Primary Accent: `#38BDF8` (sky cyan) | Secondary Accent: `#34D399` (emerald)

## Typography Hierarchy Floor

- Slide Action Title: `24-26 pt` Bold (max 2 lines)
- Subtitle / Metadata: `12-13 pt` Regular
- Big KPI Metric: `32-44 pt` Bold
- Card / Section Heading: `15-17 pt` Bold
- Body Copy & Bullets: `12-14 pt` Regular (never below `11 pt`)
- Table Cells & Chart Labels: `10-12 pt` (never below `10 pt`)
