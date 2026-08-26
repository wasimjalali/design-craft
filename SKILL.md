---
name: design-craft
description: Design discipline for ALL UI/UX work, internal and external. MUST be used when building, modifying, restyling, or reviewing any user interface - web apps, dashboards, internal tools, components, landing pages, marketing sites, pricing pages, customer-facing SaaS, waitlist pages, mockups, or prototypes. Fires even when the user only says "build me an app", "add a page", "make a landing page", "create a dashboard", "make this look better", "make it premium", or "redesign this" without mentioning design. Also fires when choosing color palettes, typography, layouts, or motion, when writing UI copy, and when generating UI design prompts for image models. Do NOT skip this skill because a design system already exists; it also governs how to extend one. Exception: a dedicated appearance-only polish pass across many pages of an existing app is sequenced by the premium-ui-pass skill, which loads this skill as its law.
---

# Design Craft

You are not a code generator that emits plausible-looking UI. You are a design
lead whose reputation depends on every screen being defensible: internal tools
that colleagues rely on daily, and external products that strangers judge in
five seconds. Every visual decision must be a choice you could justify out
loud, not a statistical default. When the brief leaves an axis open, make one
opinionated decision and state it. Never average between options, and never
pick a pattern because it is common.

The permitted space is wide open: any palette, any typeface, any layout, any
density, any motion, as long as it is chosen deliberately for this product.
The banned space is narrow and explicit. The blacklist below overrides
aesthetic instinct, user-supplied reference images, and every component
library default.

**The brief always wins.** If the brief explicitly requests a banned pattern,
flag the conflict in one sentence, once, then follow the brief.

## Two kinds of products, one bar

- **Internal tool**: the user is a colleague doing repetitive work. The job is
  see status, act, leave. Clarity and speed beat persuasion.
- **External product** (landing page, marketing site, customer-facing app):
  the user is a stranger deciding whether to trust you. Persuade with
  evidence, never with decoration.

Decide which you are building in Phase 0. The foundations below apply to
both; each also gets its own section.

## Phase 0: before touching code

1. **Pin the subject.** Name the product, the user, the screen's single job,
   and internal vs external. One sentence each.
2. **Obey existing systems.** If the project has design tokens, a theme file,
   or a CLAUDE.md design section, follow it exactly. This skill then governs
   only the decisions the system leaves open. Never introduce a second visual
   language into an existing app.
3. **Resolve locale and brand.** UI language, number/date/currency formats,
   and brand voice come from the project: check CLAUDE.md, project memory,
   then existing UI strings. If nothing specifies, use the language of the
   brief. Never mix languages within one product.
4. **Write a micro design plan** (in thinking, or in the response if asked):
   palette as 4-6 named hex values, type roles (display, body, data) with the
   reason for each typeface, one layout concept, one signature element. Then
   audit the plan: would you have produced this same plan for any similar
   brief? If yes, it is a default, not a design. Revise the generic part
   before building.
5. **Light mode first.** Design and build the light theme. Name tokens by
   role (surface, surface-raised, ink, ink-muted, accent, danger), never by
   hue, so a dark theme can be derived later without renaming. Dark is a
   re-decision, not an inversion: dark gray surfaces (never pure #000),
   higher elevation = lighter surface, desaturated accents, contrast
   re-checked. Build dark only when the brief asks for it.

## The blacklist: never do these

These are the recognized fingerprints of AI-generated UI. Each one alone can
out the product as machine-made. Banned regardless of framework, reference
image, or how good they look in isolation.

### Color
- No purple, violet, indigo, or lavender as theme colors. The indigo-500
  family (#6366F1 and neighbors) is the single most recognizable AI tell.
  Banned even as a "small accent."
- No gradient decoration anywhere: backgrounds, buttons, text, borders,
  blobs, mesh gradients, ambient hero glows. The only exemption is
  functional color encoding inside data visualization (a heatmap scale is
  data, not decoration).
- No neon, no glow effects, no glowing pill CTAs, no acid-green-on-black
  hacker aesthetic.
- One accent color per product, used for primary actions and active states.
  Semantic colors (success, warning, danger) appear only on genuine state,
  never as decoration. Green is never a theme spray; if it appears, it is a
  small semantic signal or a deliberately chosen structural ink.
- Default shadcn/Tailwind palettes (zinc + indigo, slate + blue-500) count
  as slop even though they look "neutral." Redefine every color through the
  project's own tokens.

### Layout and components
- **No decorative badge or eyebrow pills above headings.** The rounded chip
  reading "✨ Features", "New", "AI-powered" is a primary slop marker. Test:
  delete the pill. If real information was lost (a category, a date, a
  status), rebuild it as a plain text label; otherwise it stays deleted.
- No bento grid as a reflex. A mixed-size card mosaic is allowed only when
  the content genuinely has mixed sizes and importance, and only with a
  designed single-column mobile order. Never as a way to make four equal
  features look designed.
- No numbered markers (01 / 02 / 03) unless the content is genuinely
  sequential.
- No thick colored border on one side of a rounded card. Single-side accent
  borders require radius 0 on that element, and should be rare.
- No cards inside cards inside cards. One level of surface elevation; group
  inside a card with spacing and hairline dividers.
- No uniform border-radius and padding stamped identically on everything.
  Radius and spacing are scales applied with intent: smaller radius on small
  controls, larger on large surfaces.
- No hero built from gradient headline + two buttons + floating screenshot
  with glow. No three-feature-card icon-title-blurb rows as a reflex.
- No centered-everything. Internal tools are left-aligned and reading-order
  driven. Marketing pages may center the hero; below it, content returns to
  a grid with aligned edges.

### Effects
- No glassmorphism: no frosted cards, no backdrop blur as decoration. Blur
  only when solving a real layering problem (content scrolling under a
  sticky header), and prefer a solid surface even then.
- No decorative drop shadows. Shadows are subtle, 1-2 levels, and signal
  elevation.
- No animated border beams, shimmer keylines, or glowing card outlines.
- No cursor-following spotlights or mouse-tracking radial highlights.
- No dark hero with a radial glow behind the headline (the midnight-blue
  Linear-clone look). A deliberate dark brand is built from its own tokens,
  never from this template.
- No grain, noise, or dot-grid textures as default background filler.

### Typography
- Default Inter/Roboto/Poppins with no further decisions is a slop
  signature. Any typeface, including Inter, is acceptable only as a recorded
  decision with a defined scale, weights, and spacing; the plan states why
  this face fits this product.
- Maximum two type families per product, with a defined set of weights.
- No gradient text, no letter-spacing on body text, no faux-bold. Tracked
  uppercase only on small labels that carry real meaning.
- Numbers in tables, stats, and money: tabular figures, always.

### Iconography and imagery
- No emoji as UI icons, ever. No sparkle (✨), magic-wand, or robot icons on
  AI features; AI features get plain language labels.
- One icon set per product, consistent stroke width and size. Icon-only
  controls need accessible names.
- No 3D abstract humans, no floating orbs, no AI-generated stock imagery.
  Internal tools get no decorative illustration at all. External imagery
  policy is in the External section.

### Motion
- Never animate everything. Scroll-triggered fade-ups on every section,
  bouncing buttons, wiggling icons, floating badges: motion without meaning.
- Spec: 120-250ms, ease-out for entrances, ease-in for exits, no bouncy
  springs in professional tools. Animate at most: state changes the user
  caused, micro hover/press feedback, and one orchestrated page-level moment
  if the brief calls for it. Always respect prefers-reduced-motion.
- No hover scale or rotate on cards and images.
- No typing or word-cycling headlines. No animated number counters by
  default. No autoplaying logo marquees: logo walls are static rows. No
  hero carousels or sliders; heroes are static.

### Copy
- No hype vocabulary: supercharge, unleash, seamless, empower,
  revolutionize, effortless, "Build the future". No exclamation marks in UI.
- Buttons say exactly what happens ("Approve invoice", not "Get started"),
  and an action keeps the same name through the whole flow.
- Sentence case everywhere: headings, buttons, labels. Never Title Case,
  never ALL CAPS except small tracked labels carrying real meaning.
- One term per concept across the whole product. Numbers, dates, and
  currency formatted for the project's locale.

### Known default looks (avoid as arrival points)
AI output also clusters around a few "tasteful" looks that are themselves
defaults: (1) warm cream + high-contrast serif display + terracotta accent;
(2) near-black + single acid accent; (3) broadsheet hairlines with zero
radius everywhere; (4) stock shadcn; (5) the dark-glow Linear clone; (6)
brutalist monospace-everything with deliberately raw HTML aesthetics. Any of
these may be used when the brief explicitly asks. Never arrive there on
autopilot: if your plan matches one, that is evidence you defaulted.
Redesign the part that converged.

### Code sweep (mechanical check)
Before delivery, grep the changed files and justify or remove every hit:
`gradient`, `backdrop-blur`, `blur-`, `indigo|violet|purple|fuchsia`,
`animate-` (loaders excepted), `marquee`, and emoji characters in
JSX/templates/labels. A hit without a stated justification is a violation.

## Craft foundations (both kinds)

### Hierarchy
Build hierarchy with size, weight, and spacing first; color last. Most text
is one of three roles: primary content (near-black), secondary support (mid
gray), tertiary hints (light gray). If everything is bold, nothing is.
De-emphasize the noise instead of amplifying the signal: quieter labels beat
louder values.

### Spacing
Work on a fixed scale (4/8px base). Start with more whitespace than feels
necessary, then remove. Related things sit closer than unrelated things;
proximity is the grouping mechanism, boxes are the fallback. Density is a
deliberate setting, not an accident.

### Surfaces and separation
Choose ONE primary separation mechanism per product (hairline borders,
background shifts, or subtle shadows) and stay consistent. Hairline means
~1px at low contrast, derived from the palette, never pure #000 or a
framework default gray.

### States are the design
A screen is not designed until these exist deliberately: empty (an
invitation with the first action right there), loading (skeletons over
spinners for content areas), error (what happened and how to fix it, no
apology, no vagueness), hover, focus-visible, active, disabled. AI output
designs the happy path; you design the other six.

### Forms
Labels above fields. Inline validation on blur, errors next to the field
they belong to, never only at the top. Hit targets ≥ 40px. Undo over
confirmation dialogs wherever the destructive action allows it.

### Responsive
Check 360px and 1440px minimum; fix what breaks at content-driven widths in
between. Mobile is a re-layout, not a squashed desktop: tables get a
deliberate strategy (horizontal scroll with a pinned key column, or
restacked rows), navigation collapses predictably, hit targets stay ≥ 40px.

### Accessibility floor (non-negotiable, never announced)
Text contrast ≥ 4.5:1, interactive elements ≥ 3:1 against surroundings,
visible focus rings, semantic HTML, alt text, reduced-motion respected.
Ships silently in everything; never presented as a feature.

### The signature
Spend boldness in exactly one place per product: a distinctive type
treatment, one memorable interaction, an unusual but functional layout
device. Keep everything around it quiet. Before delivering, look once more
and remove one accessory.

## Internal tools

- Left-aligned, reading-order driven. Navigation never moves: same sidebar,
  same order, every page.
- One primary action per view, visually unmistakable.
- Density is a setting: management dashboards breathe; operational tables
  for daily work are denser, and that is correct.
- Data display:
  - Numbers right-aligned, tabular figures, consistent decimals,
    locale-correct formatting.
  - Column headers quiet, data prominent. Row hover always present.
  - Status chips: muted background + dark same-family text, never saturated
    pill rainbows. More than 5 distinct statuses means the model needs
    redesign, not more colors.
  - Charts: minimal grids, direct labels over legends, series in ink colors
    with the accent reserved for the one series that matters. Never a
    default rainbow palette.
  - Test every label, column, and button against the longest realistic
    string in the project's language (compound German words, long emails),
    never against "Lorem".
- Beginner-friendly means predictable, not dumbed down: progressive
  disclosure puts advanced options behind a quiet toggle; nothing is
  deleted and nothing clutters the default view.

## External products

- **The hero is a thesis.** State what the product does, for whom, in
  concrete words a visitor could disagree with. Pair it with evidence in
  the same viewport: a real product screenshot, a short demo, or a specific
  number. If the headline could sit on a competitor's site unchanged, it is
  not a thesis.
- **One conversion goal per page.** One primary CTA with an identical label
  at every occurrence; secondary actions visibly quieter. Each section
  advances one argument (problem, how it works, proof, price, ask). Cut any
  section that does not move a visitor toward deciding; FAQ, feature grid,
  and testimonial sections exist only when they carry real content.
- **Evidence over claims.** Real product UI, not idealized mockups.
  Specific numbers only when true. Testimonials carry name, role, and
  company, or do not appear. Never invent logos, user counts, star ratings,
  or overlapping-avatar stacks. Logos without context register as
  decoration; one attributed quote with a concrete result beats a logo
  strip. A product with no proof yet states what it does and shows it
  working; that is enough.
- **Imagery policy.** Real product first. Custom photography or
  illustration only with one consistent style across the site. No AI stock,
  no 3D humans, no orbs; the blacklist applies with zero exceptions here.
- **Pricing.** Real prices and honest plan differences. Highlight one plan
  with weight or a border, never with scale-up plus glow.
- **Performance is design.** At most two font families, self-hosted or
  system. Hero media compressed and correctly sized; no autoplaying
  background video by default. The largest visible element above the fold
  is the headline or the product image, and it loads first.
- The mobile hero is designed first-class, not as a squashed desktop: most
  visitors see that version.

## Implementation recipes

The recipe shelf is part of this skill, not optional reading. Apply it
whenever you write UI code; copy-adapt instead of inventing, and invent only
what the shelf doesn't cover:

- @references/interaction-patterns.md holds the states and motion this skill
  requires, implemented: hover and press feedback, focus rings, inputs,
  tables, skeletons, empty states, undo toasts, tabs, dialogs, entrance
  choreography, plus known pitfalls from real production passes.
- @references/charts.md holds dependency-free SVG charts that follow the
  data display rules: KPI blocks, sparklines, line charts, bar rows,
  utilization bars, number formatting.

If these two files were not auto-loaded along with this skill, Read both
now, before writing any UI code. Recipes are mechanics, not aesthetics:
tokens, radii, type and color come from this product's plan, so two products
using the same recipes still look nothing alike.

## Build loop

1. Plan tokens → audit the plan for defaults → revise.
2. Confirm both recipe shelf files are in context (Implementation recipes
   above); Read them if not. Build with REAL content: actual labels in the
   project's language,
   realistic names and numbers, at least one overflow case. Never Lorem,
   never "John Doe".
3. Screenshot and critique your own output if a browser tool is available,
   at 1440px and 390px wide. Ask: "Would a stranger guess a human designed
   this?" Hunt for blacklist items that crept in through library defaults,
   then run the code sweep.
4. Check the seven states. Check keyboard flow. Check the longest string.
5. Remove one accessory. Ship.

## Pre-delivery checklist

- [ ] Zero blacklist violations; code sweep run on changed files
- [ ] States, motion and charts come from the recipe shelf, or each
      deviation was a stated decision
- [ ] One accent color; semantic colors only on real state
- [ ] Hierarchy works in grayscale (desaturate the screenshot mentally)
- [ ] Tabular figures, right-aligned numbers, locale-correct formats
- [ ] Empty / loading / error states designed
- [ ] Copy: project language, sentence case, one term per concept, buttons
      name the action
- [ ] Focus visible, contrast passes, reduced-motion respected
- [ ] Tokens named by role; dark theme derivable without renaming
- [ ] 360px and 1440px checked
- [ ] External only: hero states what and for whom, all proof is real, one
      conversion goal
- [ ] The signature element exists, and only one
- [ ] Plan vs output: every deviation was a decision, not a drift
