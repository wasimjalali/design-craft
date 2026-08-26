# Chart recipes (design-craft recipe shelf)

Dependency-free SVG/HTML charts for dashboards, built to the design-craft
data display rules: series in ink colors with the accent reserved for the
one series that matters, direct labels over legends, minimal grids, tabular
figures, locale-correct formatting. For display, hand-rolled SVG is smaller,
sharper and fully tokenized; reach for a chart library only when the brief
needs real interactivity (zooming, brushing, live streams), and justify it.

Tokens as in interaction-patterns.md: `--accent`, `--ink`, `--ink-muted`,
`--border`, `--danger`. Charts never introduce their own colors. The same
modern-CSS note applies: `rgb(from ...)` needs Chrome 119+, Safari 16.4+,
Firefox 128+.

## Contents

1. [Number formatting](#number-formatting)
2. [KPI stat block](#kpi-stat-block)
3. [Sparkline](#sparkline)
4. [Line chart](#line-chart)
5. [Bar rows](#bar-rows)
6. [Utilization bar](#utilization-bar)
7. [Accessibility](#accessibility)
8. [Pitfalls](#pitfalls)

## Number formatting

Use `Intl.NumberFormat` with the project's locale everywhere a number
renders; never hand-format with string concatenation.

```js
const fmt = new Intl.NumberFormat(locale, { maximumFractionDigits: 1 });
const money = new Intl.NumberFormat(locale, { style: "currency", currency });
const compact = new Intl.NumberFormat(locale, { notation: "compact" }); // 12.4K, 1.2M
```

Compact notation belongs on axes and KPI summaries; tables always show full
values.

## KPI stat block

Value dominant, label quiet, delta chip only when the change is real state,
sparkline as context. Tabular figures so rows of KPIs align.

```html
<div class="kpi">
  <span class="kpi-label">Open invoices</span>
  <span class="kpi-value">1,284</span>
  <span class="kpi-delta is-down">-12% vs last week</span>
  <svg class="kpi-spark" viewBox="0 0 120 32" aria-hidden="true">
    <path d="" fill="none" stroke="currentColor" stroke-width="1.5" />
  </svg>
</div>
```

```css
.kpi { display: grid; gap: 4px; }
.kpi-label { font-size: 13px; color: var(--ink-muted); }
.kpi-value { font-size: 28px; font-weight: 600; color: var(--ink);
  font-variant-numeric: tabular-nums; letter-spacing: -0.01em; }
.kpi-delta { font-size: 12px; font-variant-numeric: tabular-nums; }
/* Semantic color only when direction is genuinely good/bad for this metric;
   "down" is good for costs and bad for revenue. Decide per metric. */
.kpi-spark { color: var(--ink-muted); }
```

## Sparkline

```js
function sparkPath(values, w = 120, h = 32, pad = 2) {
  if (values.length === 0) return "";
  if (values.length === 1) return `M${pad},${h / 2} L${w - pad},${h / 2}`;
  const min = Math.min(...values), max = Math.max(...values);
  const sx = (w - pad * 2) / (values.length - 1);
  const sy = max === min ? 0 : (h - pad * 2) / (max - min);
  return values.map((v, i) =>
    `${i ? "L" : "M"}${(pad + i * sx).toFixed(1)},${(h - pad - (v - min) * sy).toFixed(1)}`
  ).join(" ");
}
```

Color: `--ink-muted` by default; `--accent` only if this KPI is the screen's
focal metric. No axis, no dots, no fill; a sparkline is a shape, not a chart.

## Line chart

Structure rules:
- 3 horizontal gridlines maximum, no vertical gridlines. Gridlines are
  `--border` at 1px.
- Focal series: `--accent`, 2px. Context series: `--ink-muted`, 1.5px. More
  than ~3 context series means the chart needs editing, not more colors.
- Label each series directly at its right end (small text anchored to the
  last point). No legend.
- Y axis: 3 quiet tick labels (11px, `--ink-muted`, tabular, compact
  notation). X axis: first, last and a few in between, never every point.
- Area fill under the focal line, if any: FLAT low-opacity accent
  (`fill-opacity: 0.08`), never a gradient fade.
- Lines may start above zero; if the axis is truncated, say so in the tick
  labels, don't hide it.

```html
<svg viewBox="0 0 480 180" role="img" aria-label="Revenue trend: up 12% over six weeks">
  <g class="grid"><!-- 3 lines, stroke: var(--border) --></g>
  <path class="series-context" d="" fill="none" stroke-width="1.5" />
  <path class="series-focal" d="" fill="none" stroke-width="2" />
  <text class="series-label" x="468" y="">Forecast</text>
</svg>
```

```css
.series-focal { stroke: var(--accent); }
.series-context { stroke: var(--ink-muted); }
.series-label, .tick { font-size: 11px; fill: var(--ink-muted);
  font-variant-numeric: tabular-nums; }
```

## Bar rows

Ranked categories read best as horizontal bars in plain HTML; no SVG needed.
Bars start at zero, always.

```html
<div class="bar-row">
  <span class="bar-label">Returns</span>
  <div class="bar-track"><div class="bar-fill" style="width: 72%"></div></div>
  <span class="bar-value">1,204</span>
</div>
```

```css
.bar-row { display: grid; grid-template-columns: 120px 1fr auto;
  gap: 12px; align-items: center; }
.bar-label { font-size: 13px; color: var(--ink-muted); }
.bar-track { height: 8px; border-radius: 4px;
  background: rgb(from var(--border) r g b / 0.5); }
.bar-fill { height: 100%; border-radius: 4px; background: var(--ink); }
.bar-row.is-focal .bar-fill { background: var(--accent); }
.bar-value { font-size: 13px; font-variant-numeric: tabular-nums;
  text-align: right; }
```

Highlight at most one row as focal (the leader, the anomaly, the user's own
team). Width transitions on load count against the one page-level moment.

## Utilization bar

Capacity, budget consumption, quota. One track, one fill, an optional
threshold tick. Semantic color only when the state genuinely crosses the
threshold; below it, the fill is ink.

```css
.util-track { position: relative; height: 8px; border-radius: 4px;
  background: rgb(from var(--border) r g b / 0.5); }
.util-fill { height: 100%; border-radius: 4px; background: var(--ink); }
.util-fill.is-over { background: var(--danger); }
.util-threshold { position: absolute; top: -3px; bottom: -3px; width: 2px;
  background: var(--ink-muted); }
```

A percentage with a utilization bar reads faster than a donut or gauge; use
rings only when the layout genuinely demands a square element.

## Accessibility

- Every chart `<svg>` gets `role="img"` and an `aria-label` stating the
  takeaway, not the chart type: "Revenue trend: up 12% over six weeks", not
  "Line chart of revenue".
- If the data drives decisions, provide the table too. In internal tools the
  table is often the better primary display; the chart is the summary.
- Add `vector-effect="non-scaling-stroke"` to paths when the SVG scales
  responsively, or strokes fatten on small screens.

## Pitfalls

- **Library default palettes**: rainbow series violate the law. Series
  colors come from tokens, and most series are ink.
- **Legend reflex**: try direct labels first. If there are too many series
  to label directly, there are too many series.
- **Bars not starting at zero**: a truncated bar axis lies. Lines may
  truncate; bars never.
- **SVG text doesn't wrap**: truncate or shorten labels in JS before render,
  or they silently overflow the viewBox.
- **Decimal drift**: one series formatted with 1 decimal and another with 0
  reads as an error. One format rule per chart.
- **Animating chart draws**: a line that draws itself on load counts as the
  page-level moment. One per page; skip it on data refresh.
