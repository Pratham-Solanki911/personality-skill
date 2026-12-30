# Core UI Craft & Hard Floor

Synthesized from `impeccable`, `hallmark`, and `taste-skill`. Load before any UI design or frontend code.

> **HARD GATES:**
> 1. **Pre-code:** Before writing/changing UI (even on half-baked apps), a **separate subagent** must run [philosophy-and-journey.md](philosophy-and-journey.md), ask intention-check questions, and get user approval on `.design-docs/`.
> 2. **Adversarial Sidecar Loop:** Alongside UI building, deploy a **separate adversarial subagent** running [qa-uat-and-details.md](qa-uat-and-details.md) to attack scroll/scrollbars, resize/zoom, buttons, stress states, and UAT flows — iterate fixes until it returns `PASS`.
> 3. **Never commit** `.design-docs/` or QA/UAT reports to git unless explicitly asked.

## 1. Surface Mode & Brief Supremacy

- **The brief wins.** Honor pinned aesthetics, eras, materials, fonts, and palettes even against default anti-slop warnings.
- **Refinement vs. Redesign:** Refinement preserves incumbent identity, layout, and copy outside scope. Redesign keeps product truth/wiring and commits fully to a replacement visual world (never half-polish an old look).
- **Scale ambition to surface mode:**
  - **Persuade** (landing, marketing, pricing): bold POV, working primary action visible immediately, proof only this product has.
  - **Operate** (apps, dashboards, tools): precision and restraint. The visual world lends **4 things only**: *type, palette, density, and 1 signature move*. Navigation and controls stay familiar platform standards — never dress a working tool as a costume (no fake terminal bezels or newspaper layouts).
  - **Read** (docs, articles): comprehension, 60–75ch measure, 1.65–1.75 line-height, scannable hierarchy.
  - **Experience** (portfolios, showcases): artifact leads, chrome recedes.

## 2. Hard CSS & Access Floor (Non-Waivable)

- **Tokens only:** Declare every color, font, and spacing value in `:root` / theme tokens (`--space-3xs` 2px through `--space-4xl` 144px). Zero literal colors or font-families past the token block.
- **Layout safety:** `overflow-x: clip` on `html` and `body` (never `hidden` or `100vw`). Hero uses `dvh`/`svh` (never `vh`). Image grid tracks use `minmax(0, 1fr)`; display heads use `overflow-wrap: break-word; min-width: 0`. Cap container (`1360–1520px`) and center so 1920px grows gutters, not column counts.
- **Contrast & focus:** Body/placeholder >=4.5:1 (target 7:1); large text, icons, field edges, and focus rings >=3:1. Every interactive element has an **instant** `:focus-visible` ring (never fades in). Dark panels swap text color in the same rule; never put gray text on a colored surface.
- **Motion safety:** Never `transition: all`; animate `transform` and `opacity` (plus smooth `clip-path`/`filter` when warranted), never `width`/`height`/`top`/`left`. Always include `prefers-reduced-motion: reduce`. Content must remain visible at rest with JS off (no `opacity: 0` traps without `.js` scoping or `@starting-style`).
- **Browser surfaces:** Theme `::selection`, `caret-color`, `scrollbar-color`, focus rings, and `tabular-nums` on comparing figures.

## 3. Color, Type, Surfaces & Motion

- **OKLCH 4-layer palette:** Tinted Paper (light L 92–98 or dark L 12–18, chroma 0.005–0.015), Tinted Ink (L 16–24 or 88–96), 5–9 tinted neutrals (never pure `#000`/`#fff` or zero-chroma grays outside intentional minimal paper), 1 Accent (chroma 0.12–0.22) + paired `--color-accent-ink`.
- **Declare color posture:** *Restrained* (<5% accent signal), *Committed* (30–60% field color), *Full palette* (3–4 named roles), or *Drenched* (surface is the color).
- **Type:** <=2 families (display + body; 3rd only as 1 single-role outlier), <=3 weights at contrasting extremes (e.g., 400 + 700). Body >=16px, measure 45–75ch, `text-wrap: balance` on heads and `pretty` on body, `font-synthesis: none`. Heads are **one weight, one style, one color** (no single italic or highlighted word inside a roman heading). Labels/nav/table heads use body face a step smaller, sentence case, untracked.
- **Surface ladder:** Whitespace -> 1px hairline -> tinted well (no border) -> card (border OR soft offset shadow, never both). Vary rungs across seams. Never nest cards inside cards.
- **Motion:** Exponential `--ease-out` for arrivals, `--ease-in` for exits (60–75% of enter duration), **Frequency of Use law** (frequent actions = instant/`80–120ms`; rare milestones = `250–400ms`), Doherty `<400ms` feedback. Start entrances from `scale(0.97)` + `opacity: 0` (never `scale(0)`), button press `scale(0.97)`, directional slides for steppers, disable transitions for 1 frame during Light<->Dark theme toggle. Tooltip warm-up: delay first (`400–800ms`), `0ms` for adjacent siblings and focus. Hover gives 1 clear signal on container, never zooming images or reacting on non-interactive elements.

## 4. Anti-Slop Refusals

Refuse unless explicitly pinned by the brief:
- Purple-to-blue/pink gradients, cyan-on-dark, stock Tailwind defaults (`slate`/`indigo`), gradient text, zero-offset neon glows/aurora blobs, cream+serif+terracotta cliché.
- 3-column equal icon+heading+text card grids, 4-box KPI stat grids (prefer hairline test-bench logs or compact `<dl>` rails), **giant `0` / `0%` hero stats** (scans as failure — use positive ratios like `5/5 refused` or `100% verified`), side-stripe accent bars on rounded cards, eyebrow kickers above headings, `01/02/03` numbering without sequence meaning, middle-dot meta strings (`A · B · C`), arrows glued to links (`Learn more ->`), emoji/sparkles (`✨`) as icons, mono-as-costume on non-code labels, hand-drawn browser/OS window chrome.
