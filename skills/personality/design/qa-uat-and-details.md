# Adversarial Sidecar: Attention to Detail, UI QA & UAT

Synthesized from `vercel-labs/web-interface-guidelines`, `jakubkrehel/skills` (`viewport-audit`, `break`, `better-ui`, `better-layout`, `better-accessibility`), `anthropics/webapp-testing`, and `ooiyeefei/uat-testing`.

## MANDATORY SIDECAR LOOP (For Main Agent & Adversarial Subagent)

1. **Always run as a separate adversarial subagent alongside UI building.** Never let the builder self-grade its own UI. As soon as a UI screen, flow, or component is built/edited, the main agent MUST deploy a **separate subagent** (fresh context, adversarial reviewer stance: *assume it is broken until proven otherwise*) running this file.
2. **Builder <-> Adversarial Sidecar Feedback Loop (Blind Critic):**
   - **Builder** ships UI slice -> passes rendered URLs, screenshots, and measurements to **Sidecar** **without the builder's design rationale** (withholding excuses prevents the critic from rationalizing flaws).
   - **Sidecar** inspects live render, DOM, console/network, and code against Sections 1–5 below -> emits strict **`PASS` or `FAIL`** with `file:line` + screenshot/repro evidence.
   - On **`FAIL`** (any auto-HIGH trigger, broken UAT step, or forgotten micro-detail): **Builder** fixes all findings in one batch and re-submits to the **same Sidecar** for re-verification.
   - Repeat until **`PASS`** (circuit breaker: after **3 failed rounds** on the same issue, stop and surface the blocker + evidence to the user).
3. **Never commit QA/UAT artifacts** (screenshots, temp reports, `.design-docs/`) to git unless explicitly asked.

## 1. Scroll & Scrollbars (The Most Forgotten Surface)

- **Native dark/light chrome:** Set `color-scheme: light dark` (or `dark` on `<html>`) so native scrollbars, checkboxes, and `<select>` dropdowns match the theme (explicitly set `background-color` + `color` on `<select>`/`<option>` for Windows dark mode).
- **Custom scrollbars & stability:** Theme `scrollbar-color` and `scrollbar-width: thin` from palette tokens; use `scrollbar-gutter: stable` on scroll panes/modals so opening a scrollbar never shifts layout sideways.
- **No scroll chaining:** Add `overscroll-behavior: contain` to modals, drawers, sidebars, and nested scroll boxes so wheel/touch scroll never drags the page underneath.
- **Sticky clearance:** Set `scroll-padding-block-start: var(--header-height)` on `html` (or `scroll-margin-block-start` on anchors — never both) so anchor links and keyboard-focused elements never hide under sticky headers/footers.
- **Keyboard-scrollable regions:** Any overflow container with no focusable children gets `tabindex="0"`, `role="region"`, and an `aria-label` so keyboard users can scroll it.
- **Horizontal scroll cues:** If a strip scrolls sideways, make the last item visibly peek past the edge (or add scroll fade/controls) so hidden items don't look complete.
- **True overflow check:** `overflow-x: clip` on `html, body` (never `100vw`). Always verify `document.documentElement.scrollWidth <= clientWidth` — `overflow-x: hidden` hides broken overflow instead of fixing it.

## 2. Viewport Resize, Zoom & Breakpoints

- **Test across edges:** Audit at `320px`, `375px`, `768px`, `1280px`, `1440px`, `1920px`, **1px on each side of every breakpoint**, and **200% browser zoom** (never set `user-scalable=no` or `maximum-scale=1`).
- **Component-level responsiveness:** Use `@container (width < ...)` for components that live in sidebars or split panes instead of hardcoding viewport widths.
- **Shrink & wrap rules:** Put `flex-shrink: 0` on icons/avatars, `min-width: 0` on truncating flex siblings, and `minmax(0, 1fr)` on CSS Grid tracks so long strings never blow out rows.
- **Viewport height & notches:** Use `100dvh` (not `100vh`) for full-height panes/modals; modals get `max-height: 100dvh` with a scrolling body and pinned footer actions; float/sticky bars use `env(safe-area-inset-*)` and never eat >1/3 of phone landscape height.
- **Broken vs. Awkward audit:** Flag orphan single items on a grid's last row, stretched desktop buttons/inputs, fixed-width boxes clipping text, and label-value pairs drifting apart on wide screens.

## 3. Buttons, Button Text & Controls

- **No awkward button wrapping:** Size buttons by content (`padding-inline`, `max-width: 100%`, never fixed `width: 96px`), keep labels concise with `white-space: nowrap`, and wrap the *button row* (`flex-wrap: wrap; gap: 12px`).
- **Optical alignment:** Give the icon side of an icon+text button `2px` less inline padding than the text side; nudge play triangles `+2px` right (`translateX(2px)`).
- **Loading state without width jump:** Keep button width stable when switching to a spinner (overlay spinner over invisible label text or reserve width); disable re-clicks during flight, and keep submit enabled until the request starts.
- **Hit areas & clearance:** Expand small controls (<=20px) to `44×44px` via `::after` on `<button>`/`<label>` (never colliding with adjacent controls). Space bordered controls `>=12px` apart; borderless icon buttons `>=24px` apart.
- **Click & focus hygiene:** Add `pointer-events: none` + `aria-hidden="true"` to decorative overlays/glows so they never steal clicks. Set explicit `type="button"` on non-submit buttons, `touch-action: manipulation` (kills mobile tap delay), instant `:focus-visible` rings (`outline-offset: 2px`), and `cursor: not-allowed` + `opacity: 0.55` + `disabled` together.
- **Truncation & tooltips:** Never rely on hover-only `title` attributes; truncated text must expose the full value via click, expand, or focus-accessible tooltip.

## 4. Forgotten Micro-Details & Stress Tests (`break` Axes)

- **Browser surfaces & micro-craft:** Theme `::selection`, `caret-color`, `accent-color`, concentric border radii (`outer = inner + padding`), `1px` subtle inset `outline` on photos (`outline-offset: -1px`), match icon stroke width to text weight (`1.5px` regular, `2px` semibold), fade horizontal scroll edges with `mask-image`, and `tabular-nums` on live counters/tables.
- **Zero-shift type & containers:** Reserve bold tab width (`::after { content: attr(data-text); font-weight: 700; visibility: hidden }`) so active tabs never shift neighbors; middle-truncate file names so `.ext` stays visible; set `text-underline-offset: 0.2em` and `sup { line-height: 0 }`; apply uniform left/right cell padding on highlighted table rows (never flush-edge); never wrap `{children}` in an extra inner `<div>` that breaks `grid`/`flex`/`gap-*` passed via `className`; avoid `100svh` dead voids on mobile.
- **Forms & punctuation:** Never block `onPaste`; set `spellCheck={false}` on emails/codes/keys; use `…` in loading states (`Saving…`) and `&nbsp;` inside unit pairs (`10 MB`, `⌘ K`); wrap brand/code tokens in `translate="no"`.
- **Stress fixtures (before calling a component done):** Test **empty string**, **1 word**, **3 sentences**, **unbreakable 60-char URL**, **emoji/diacritics**, **0 / 1 / 10× items**, and **loading / error / disabled** states.

## 5. QA & UAT Execution Protocol (Reconnaissance -> Verify -> Report)

1. **Scope from truth:** Read `.design-docs/USER_JOURNEY.md` (if present), feature spec, and `git diff` to build a focused UAT matrix: **P1 Happy Paths** · **P2 Errors, Empty & Negative Inputs** · **P3 Reload Persistence & URL State** · **P4 Resize (320px–1920px), Scroll & Keyboard-Only Tab/Escape**.
2. **Real browser verification:** Wait for `networkidle`, collect **console errors** and **failed network requests (4xx/5xx)**, verify DOM state and screenshots before asserting pass. Never mark an unrun check as passed — mark it `Not verified`.
3. **Escalation triggers (auto-HIGH):** Missing accessible name, keyboard-unreachable control, hidden focus ring, clipped content at `320px` or `200%` zoom, contrast failure, state by color/motion alone, destructive action with no undo/confirmation, unrecoverable error.
4. **Report format:** Output terse `file:line` findings + `PASS/FAIL` UAT table with screenshot evidence. Keep temporary QA/UAT reports untracked (never commit unless asked).
