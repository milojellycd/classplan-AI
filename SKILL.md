---
name: classplan-ai
description: Generate a polished weekly group-class schedule poster as a single self-contained HTML file (团课/健身周课表). Lays out classes on a 周一~周日 × 上午/中午/晚上 grid with per-period row slots, relative-time ordering, 8 switchable color themes, and one-click PNG export. Use when the user wants to make, draw, or design a 课表 / 周课表 / class schedule / timetable poster / 团课课表 / fitness schedule image.
---

# ClassPlan AI · 周课表海报生成

Generates a weekly class-schedule poster (single HTML) that is ready to screenshot or export as PNG. Start from `templates/schedule.html` — it is a complete, working reference with all layout rules, 8 themes, and export wired up. Edit its grid cells with the user's classes; reuse the CSS as-is.

## Workflow

1. Collect the class data (see **Data model**).
2. Assign each class to a period band and a row slot (see **Layout rules**).
3. Copy `templates/schedule.html`, then replace the grid cells with the user's classes. Update header title, date range, and the 3 stat numbers (节课 / 门店 / 课程).
4. Open in a browser to verify; switch themes; click **导出** to download a PNG.

## Data model

Each class has: `星期`(周一~周日) · `日期` · `开始-结束时间` · `课程类型` · `门店名称`.
Map each distinct `课程类型` to one of three color slots (`jump` / `chest` / `core`); keep one type → one hue across all themes. Add a legend.

## Layout rules (IMPORTANT — this is the core logic)

### Grid
- Columns: a time-period label column + 周一…周日 (7 day columns).
- Period bands (stacked rows): **上午 / 中午 / 晚上**.
- Default rows per band, shown even when empty: 上午 = 1, 中午 = 1, 晚上 = 2.

### Cross-period assignment (which band a class belongs to)
Assign a class to the band where it spends **more time**, NOT by start time alone.
- Boundaries: 上午 → up to 12:00, 中午 → 12:00–14:00, 晚上 → 18:00 onward.
- Example: `11:40–12:25` spends 20 min in 上午 vs 25 min in 中午 → goes to **中午**.

### Rows within a band ("有多余的课才加行" — only add a row when needed)
- A band's row count = the **max number of classes any single day has** in that band. (e.g. if one day has 2 evening classes, 晚上 = 2 rows; if some day later has 3, it becomes 3.)
- Place each class into a row by **relative time order**: earlier → upper row, later → lower row.
- A single later class goes into the **lower row** (leave the upper row empty for that day) to convey it starts later. Do **not** pixel-align to a timeline, and do **not** add an extra empty row beyond what's needed (avoids large blank areas).
- One class = one cell. Multiple classes on the same day stack vertically into separate row cells. All cards are **equal height**.

## Header & stats
- Left: round avatar (dumbbell SVG) + title + date badge (e.g. `6.1 - 6.7`) + an English subtitle.
- Right: three stat cards — total `节课`, distinct `门店` (locations), distinct `课程` (class types).

## Holiday detection (周末 / 节假日样式)

The template automatically applies weekend styling to **legal holidays** that fall on weekdays. How it works:

- Each column header (`<div class="cell col-head">`) carries a `data-date="YYYY-MM-DD"` attribute with that day's actual date.
- On page load, JS checks each date: if it's a **weekend** (Sat/Sun) **or** a **legal holiday** (法定节假日), the column gets the `weekend` class — both the header and all slot cells in that column.
- The holiday lookup table lives in the script as `HOLIDAYS_YYYY` objects (currently covers 2026). **Extend with new years** as needed using the official Chinese State Council holiday schedule.

**When generating a new schedule**: always set `data-date="YYYY-MM-DD"` on all 7 column headers. The JS handles the rest — no need to manually add `weekend` class to holiday weekdays.

## Color themes
8 built-in themes, switched via `data-theme` on `.poster` plus CSS-variable overrides:
`活力撞色`(candy, light) · `蜜桃`(peach) · `清新薄荷`(mint) · `樱粉`(sakura, pink bg) · `马卡龙`(pastel) · `深海蓝`(ocean, blue bg) · `暗夜霓虹`(neon, dark) · `果汁渐变`(juicy, gradient).
- Keep palettes bright and tasteful — avoid greasy / over-saturated / gloomy-grey colors.
- **Class-card text is always white** (`--*-ink: #fff`) in every theme — white reads cleanest and most consistent. So choose card background colors (`--jump/--chest/--core` and their `-d` ends) **saturated/deep enough that white stays readable** (avoid pale tints behind white text). Header/period/stat text uses the adaptive `--ink`/`--sub` tokens against the poster background and stays readable on its own.

## Export
Uses `html2canvas` (CDN). Two buttons with **distinct colors** (not both blue):
- `导出当前`: current theme → one PNG.
- `导出全部`: loop through all themes, exporting one PNG each.
- Settings: `scale: 2`, `backgroundColor: null`, capture the `#poster` element only.
- Add class `.exporting` to `.poster` during capture to set `border-radius: 0` and remove shadow → clean **square-corner** image.

## Tech notes
- Single self-contained HTML, no build step.
- Fonts: `Barlow Condensed` (times/numbers/stats) + `Noto Sans SC` (Chinese), via Google Fonts.
- Use SVG icons only (no emoji). Cards have `cursor-pointer` + hover lift.
- Poster is fixed `1080px` wide, centered on a neutral page background (no full-page color fill).

## Full reference
`templates/schedule.html` — the complete working file (all 8 themes, the grid, the export script). Treat it as the source of truth; edit the grid `<div class="cell slot">` blocks to place the user's classes.
