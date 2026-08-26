# Interaction pattern library (design-craft recipe shelf)

Copy-adaptable CSS/JS for the states, feedback and motion the design-craft
law requires. Recipes are mechanics, not aesthetics: every color, radius and
duration here is a placeholder token; map them to the project's own plan
first. Placeholders: `--brand` (dark identity color), `--accent` (action
color), `--accent-soft` (tinted surface), `--ink` / `--ink-muted` (text),
`--surface` (background), `--border` (hairline), `--danger` (semantic).
Recipes use modern CSS (relative color `rgb(from ...)`: Chrome 119+, Safari
16.4+, Firefox 128+); add fallbacks only when a project must support older
browsers.

Every recipe is subordinate to the design-craft blacklist. Deliberately
absent from this shelf for blacklist conflicts; do not add them back: cursor
spotlights, count-up numbers, atmosphere washes and grain overlays, gradient
text, frosted-glass badges, gradient hairlines, bento grids, site-wide
scroll-reveal systems, spring easing, glow shadows, gradient buttons.

## Contents

1. [Tokens](#tokens)
2. [Base layer fixes](#base-layer-fixes)
3. [Cards and depth](#cards-and-depth)
4. [Buttons](#buttons)
5. [Inputs and forms](#inputs-and-forms)
6. [Tables](#tables)
7. [Skeleton loading](#skeleton-loading)
8. [Empty states](#empty-states)
9. [Undo toast](#undo-toast)
10. [On-load stagger](#on-load-stagger)
11. [Checkbox tick](#checkbox-tick)
12. [Tabs](#tabs)
13. [Dialog](#dialog)
14. [Details/collapsible](#detailscollapsible)
15. [Entity card anatomy](#entity-card-anatomy)
16. [Layout: rail, offset, numerals](#layout-rail-offset-numerals)
17. [Reduced motion](#reduced-motion)
18. [Known pitfalls](#known-pitfalls)

## Tokens

```css
:root { /* or Tailwind v4 @theme */
  --ease-out: cubic-bezier(0.22, 1, 0.36, 1); /* entrances and structure */

  /* 3-tier shadow scale. Tint shadows with the brand hue, not black. */
  --shadow-card: 0 1px 0 rgb(from var(--brand) r g b / 0.04),
    0 14px 36px -18px rgb(from var(--brand) r g b / 0.20);
  --shadow-raise: 0 1px 0 rgb(from var(--brand) r g b / 0.05),
    0 18px 42px -20px rgb(from var(--brand) r g b / 0.26);
  --shadow-lift: 0 1px 0 rgb(from var(--brand) r g b / 0.06),
    0 26px 52px -22px rgb(from var(--brand) r g b / 0.30);
}
```

Durations follow the law's motion spec (120-250ms, ease-out in, ease-in
out): ~150ms hover/press, ~250ms structural (dialogs, expands, entrances).
Stagger steps add delay between items, not duration per item.

## Base layer fixes

```css
/* Tailwind v4 dropped the pointer on buttons. */
button:not(:disabled), summary, [role="button"] { cursor: pointer; }

/* Keyboard focus everywhere. Inputs with their own ring keep it
   (their :focus rule is more specific and sets outline: none). */
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }

::selection { background-color: var(--accent-soft); color: var(--brand); }
```

## Cards and depth

```css
.card {
  transition: transform 220ms var(--ease-out), box-shadow 220ms var(--ease-out),
    border-color 220ms var(--ease-out);
}
.card:focus-within { border-color: var(--accent); }    /* editing highlights the card */
.card-clickable:hover { transform: translateY(-2px); box-shadow: var(--shadow-lift); }
.card-clickable:active { transform: translateY(0) scale(0.995); }
/* Editable-but-not-clickable cards: shadow only, no lift (lift promises navigation). */
.card-hover:hover { box-shadow: var(--shadow-raise); }
```

## Buttons

```css
.btn { transition: all 150ms var(--ease-out); }  /* enumerate properties in real code */
.btn:disabled { opacity: 0.6; cursor: default; }
.btn-primary { background-color: var(--accent); }
.btn-primary:hover { transform: translateY(-1px); box-shadow: var(--shadow-raise); }
/* Press must beat hover: higher specificity, not source order. */
.btn:active, .btn:hover:active { transform: scale(0.97); }

/* Icon-only buttons: background tint on hover, never scale or rotate. */
.icon-btn { border-radius: 8px; padding: 6px;
  transition: background-color 150ms var(--ease-out); }
.icon-btn:hover { background-color: var(--accent-soft); }
```

Pending spinner for submit buttons (`0.85em` so it scales with text):

```css
.spinner { width: .85em; height: .85em; border-radius: 999px;
  border: 2px solid rgb(255 255 255 / .35); border-top-color: #fff;
  animation: spin 700ms linear infinite; }
@keyframes spin { to { transform: rotate(1turn); } }
```

## Inputs and forms

Labels above fields, validation on blur, error next to the field (the law).
Reserve the error slot so validation never shifts layout.

```css
.field { display: grid; gap: 6px; }
.field > label { font-size: 13px; font-weight: 500; color: var(--ink-muted); }
.input {
  border: 1px solid var(--border); border-radius: 8px; padding: 10px 12px;
  background: var(--surface);
  transition: border-color 150ms var(--ease-out), box-shadow 150ms var(--ease-out);
}
.input:focus { outline: none; border-color: var(--accent);
  box-shadow: 0 0 0 3px rgb(from var(--accent) r g b / 0.15); }
.input[aria-invalid="true"] { border-color: var(--danger); }
.field-error { color: var(--danger); font-size: 13px; min-height: 1.25em; }
```

## Tables

Quiet headers, prominent data, row hover always present (the law). Numbers
right-aligned and tabular.

```css
.table th { font-size: 12px; font-weight: 500; color: var(--ink-muted);
  text-align: left; padding: 8px 12px; border-bottom: 1px solid var(--border); }
.table td { padding: 10px 12px; border-bottom: 1px solid var(--border); }
.table th.num, .table td.num {
  text-align: right; font-variant-numeric: tabular-nums; }
.table tbody tr { transition: background-color 120ms var(--ease-out); }
.table tbody tr:hover { background-color: var(--accent-soft); }
/* Sticky header needs a solid background or rows show through on scroll. */
.table thead th { position: sticky; top: 0; background: var(--surface); z-index: 1; }
```

Sort affordance: a chevron on the active sort column only, not on every
header. Inactive headers show the chevron on hover.

## Skeleton loading

Skeletons over spinners for content areas (the law). Match the loaded
content's geometry (same heights, widths, gaps) so the swap doesn't jump.
The pulse is a loader, so it passes the code sweep's `animate-` exception.

```css
.skeleton { border-radius: 6px; background: var(--border);
  animation: skeleton-pulse 1.6s ease-in-out infinite; }
@keyframes skeleton-pulse { 50% { opacity: 0.55; } }
/* Reduced motion freezes it via the blanket block; static gray is correct. */
```

## Empty states

An invitation, not a dead end: one line saying what will appear here, plus
the first action as a real primary button. No illustration in internal tools.

```css
.empty { display: grid; place-items: center; gap: 10px;
  padding: 48px 24px; text-align: center;
  border: 1px dashed var(--border); border-radius: 12px; }
.empty p { color: var(--ink-muted); max-width: 36ch; }
```

## Undo toast

The law prefers undo over confirmation dialogs. Complete the action
optimistically, offer the reversal.

```html
<div class="toast" role="status" aria-live="polite">
  <span>Invoice deleted</span>
  <button class="toast-undo">Undo</button>
</div>
```

```css
.toast { position: fixed; bottom: 20px; left: 50%;
  display: flex; gap: 16px; align-items: center; padding: 10px 16px;
  background: var(--ink); color: var(--surface); border-radius: 10px;
  box-shadow: var(--shadow-raise);
  animation: toast-in 200ms var(--ease-out) both; }
@keyframes toast-in { from { opacity: 0; transform: translate(-50%, 8px); }
  to { transform: translate(-50%, 0); } }
```

Auto-dismiss after ~7s; pause the timer while hovered or focused. The undo
button is keyboard reachable without stealing focus from the page.

## On-load stagger

The recipe for the law's "one orchestrated page-level moment", when the
brief calls for one. One grid or section per page, not every grid.

```css
@keyframes card-rise { from { opacity: 0; transform: translateY(10px); } }
.stagger > * { animation: card-rise 240ms var(--ease-out) both; }
.stagger > :nth-child(1) { animation-delay: 40ms; }
/* ...step ~60ms per child, cap around: */
.stagger > :nth-child(n + 9) { animation-delay: 520ms; }
```

`fill: both` keeps the final keyframe's transform applied forever; static
`translate-y-*` utilities on the same element silently do nothing afterward.
Use margins for permanent offsets (see Known pitfalls).

## Checkbox tick

```tsx
{completed && (
  <svg viewBox="0 0 16 16" className="h-3.5 w-3.5" aria-hidden="true">
    <path d="M3 8.5 6.5 12 13 4.5" fill="none" stroke="currentColor"
      strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round" className="tick-path" />
  </svg>
)}
```

```css
.tick-path { stroke-dasharray: 24; animation: tick-draw 240ms var(--ease-out) 40ms both; }
@keyframes tick-draw { from { stroke-dashoffset: 24; } to { stroke-dashoffset: 0; } }
```

## Tabs

Underline-grow for nav bars (works with both `aria-selected` and NavLink's
`aria-current`):

```css
.tab-btn { position: relative; }
.tab-btn::after {
  content: ""; position: absolute; left: 14px; right: 14px; bottom: 0; height: 2px;
  border-radius: 2px; background: var(--accent);
  transform: scaleX(0); transition: transform 250ms var(--ease-out);
}
.tab-btn[aria-selected="true"]::after, .tab-btn[aria-current="page"]::after { transform: scaleX(1); }
```

Segmented control for primary page tabs: solid raised surface, no gradient.

```css
.seg-track { display: flex; gap: 4px; padding: 5px; overflow-x: auto;
  background: rgb(255 255 255 / .75); border: 1px solid var(--border);
  border-radius: 16px; box-shadow: var(--shadow-card); }
.seg-tab { border-radius: 11px; transition: background-color 200ms var(--ease-out),
  color 200ms var(--ease-out), box-shadow 200ms var(--ease-out); }
.seg-tab[aria-selected="true"] { background-color: var(--accent-soft);
  color: var(--brand);
  box-shadow: inset 0 0 0 1px rgb(from var(--accent) r g b / .30); }
```

Tab panel content fade-rise on switch: key the panel by active index so it
remounts.

```css
.panel-in { animation: panel-in 250ms var(--ease-out) both; }
@keyframes panel-in { from { opacity: 0; transform: translateY(8px); } }
```

## Dialog

Solid scrim, no backdrop blur; ease-out, no spring.

```css
.overlay-in { animation: overlay-fade 200ms var(--ease-out) both; }
.dialog-in { animation: dialog-in 250ms var(--ease-out) both; }
@keyframes overlay-fade { from { opacity: 0; } }
@keyframes dialog-in { from { opacity: 0; transform: translateY(12px) scale(.98); } }
```

Focus the first form field on open, not the first button (the X close
usually comes first in DOM):
`panel.querySelector("form input, form select, form textarea")`.

## Details/collapsible

```css
details[open] .collapse-body { animation: collapse-in 250ms var(--ease-out); }
@keyframes collapse-in { from { opacity: 0; transform: translateY(-4px); } }
/* Chrome 129+ gets a true height ease, everyone else keeps the fade: */
@supports (interpolate-size: allow-keywords) {
  .collapse-card { interpolate-size: allow-keywords; }
  .collapse-card::details-content { height: 0; overflow: clip;
    transition: height 250ms var(--ease-out), content-visibility 250ms allow-discrete; }
  .collapse-card[open]::details-content { height: auto; }
}
```

## Entity card anatomy

When a grid of entity cards (people, products, items) reads "scattered", the
cause is almost always labels without fixed zones: badges inline with the
name, unlabeled body text, contact/meta floating wherever content ends.
Fixed anatomy, top to bottom:

1. **Meta zone**: category label left, status chips right (max ~3, only
   genuine state). An empty left span keeps chips right-aligned when there's
   no category, so all cards share a baseline.
2. **Identity zone**: avatar + name + subtitle. Nothing else competes with
   the name; no inline badges here.
3. **Labeled body**: body text gets its own small text label (e.g. "Tasks")
   instead of floating unexplained. Clamp to ~3 lines.
4. **Anchored footer** (`mt-auto`): hairline, then contact rows, then
   identity chips. Same bottom edge on every card in the row.
5. Admin variants append an actions row after the footer; everything above
   stays identical to the read-only variant, and the two stay in sync.

## Layout: rail, offset, numerals

Timeline rail through checklist checkboxes (encodes real sequence):

```css
/* Container gets `task-rail relative`; left = checkbox center minus 1px. */
.task-rail::before { content: ""; position: absolute; left: 23px; top: 16px; bottom: 16px;
  width: 2px; border-radius: 2px; z-index: 1; pointer-events: none; opacity: .5;
  background-color: var(--accent); }
/* Checkbox node sits on the line: add `relative z-[2]` to the box. */
/* Tune opacity against your card background: 0.45 disappears on white. */
```

Offset grid (editorial rhythm):

```html
<div class="grid gap-4 lg:grid-cols-3 lg:[&>*:nth-child(even)]:mt-6">
```

Three hard rules learned from real user bug reports:
- **Single-row grids only.** In multi-row grids the nth-child checkerboard
  makes offset cards collide with the row below; users report it as a bug,
  not a design choice.
- **Never combine the offset with `h-full` children.** `height: 100%`
  resolves against the full cell, so margin + 100% overflows the row. Grid
  items stretch by default; drop `h-full` and let stretch handle heights.
- Use `margin-top`, never `transform`: entrance animations with `fill: both`
  keep their final transform and silently override static transforms.

Oversized numeral bleeding out of a card. Only when the numbers encode a
genuine sequence (phases, steps); the law bans numbered markers as
decoration.

```css
.phase-num { position: absolute; right: 4px; top: -26px; font-size: 7.5rem; line-height: 1;
  font-weight: 600; letter-spacing: -0.04em; color: var(--brand); opacity: .08;
  pointer-events: none; user-select: none; }
/* Parent needs relative + overflow-hidden; content above it needs `relative`. */
```

## Reduced motion

One blanket block at the end of the stylesheet, plus `matchMedia` in every
JS effect:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

## Known pitfalls

- **Animation fill vs static transforms**: `animation-fill-mode: both/forwards`
  keeps the last keyframe's `transform` forever; static `translate-y-*`
  classes on the same element silently do nothing. Use margins for permanent
  offsets.
- **Pseudo-element collisions**: accent bars and rails all want
  `::before`/`::after`. Map ownership before adding new ones; split into
  sibling classes when both are taken.
- **Stacking for rails/overlays**: children with transforms become stacking
  contexts at z 0; an overlay line needs `z-index: 1` on the container's
  pseudo and `z-index: 2` on the nodes.
- **mix-blend-mode on fixed overlays**: re-blends every scroll frame and
  costs FPS.
- **background-attachment: fixed**: repaints the backdrop every scroll frame
  on real devices. Headless FPS measurements look clean while users still
  feel it.
- **Playwright screenshot hangs** after CSS changes: usually stale browser
  capture state, not your CSS. Close and reopen the page before debugging
  styles.
- **Grep custom classes**: stat/label/utility classes referenced in markup
  but never defined render as unstyled text and hide for months.
- **Element screenshots downscale**: judge fine details (1-2px lines) from a
  viewport `clip` at natural scale, not element screenshots.
- **Verify visible motion, not classes**: a transition can silently not run
  while every class is correctly applied (hidden state not committed before
  the flip). Prove animation by sampling `getComputedStyle(el).opacity`
  mid-animation (~150ms in); expect staggered partial values, not all 1s.
