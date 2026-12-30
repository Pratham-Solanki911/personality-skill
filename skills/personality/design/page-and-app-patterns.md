# Page, Dashboard & Interactive Patterns

Synthesized from `hallmark`, `taste-skill`, and `impeccable`. Load when architecting a new page, dashboard, or interactive component.

## 1. Material First & Honest Slots

Inventory before designing: **Real** (supplied facts, numbers, dates, photos), **Pictures** (user assets, real product captures, or built live product — never draw fake UI mocks when the real app can be captured), **Absent** (proof omitted).
- **Missing facts:** Never invent stats, quotes, or logos. Use at most 2 honest text slots (`Venue to be announced`, subtle muted dashed outline) or cut the empty row.
- **Imagery discipline:** Show real work big; keep photography <=1/3 of the page below the hero (never two photo-led sections in a row). Zero inline SVG scenes/illustrations past icon size (use photos, real product UI, data charts, or graphic type). Never draw 24+ repetitive counting ticks/dots for a number — set the number in type.

## 2. Hero & Page Pacing (Marketing / Persuade)

- **3-second opening & fold:** Headline (<=7 words), 1 short sentence (<=12 words), primary working action, and focal visual all visible at `1280 x 800` without scrolling.
- **Primary axis:** Choose left-, right-, top-, or bottom-weighted composition (defaulting everything to a single centered axis is a tell).
- **One signature move:** Make the prompt's strongest real thing unforgettable on screen 1 (live interactive control, real product state, bold price, defining photograph).
- **Section mass & variety:** Answer one new question with evidence per scroll. Change visual scale midway. Vary section separations (whitespace, hairline, paper change, table) and avoid repeating the same composition twice in a row.
- **End on the job:** Close on what the visitor came to do (booking, buy box, live tool, download) — not a default newsletter form on non-newsletter sites.

## 3. Opening Sections Without Eyebrows

Never stack tracked-caps eyebrows over headings. Pick 1–2 alternating openings:
1. Generous air above (`>=2x` space above heading vs. below), heading flush.
2. Subject in the heading's first two words.
3. Heavy-weight inline lead-in inside paragraph 1.
4. Change of paper band or hairline rule.
5. Real `<ol>` counters when sequence matters.
6. Graphic-scale numeral (`clamp(6rem, 16vw, 14rem)`) only when a real number *is* the point.
7. Caption placed *below* content, or marginalia beside body text.

## 4. Dashboards & Interactive UI (Operate)

- **Start inside the task.** Pair answers with evidence and edits with immediate visible effects.
- **8 Calm Feedback & Micro-Interaction Laws (Charles Liu — calm, clear, secure over aggressive red banners):**
  - **1. Reward early, punish late:** Show live positive progress as the user types; hold errors until blur/submit, then clear on the first fixing keystroke. **2. Inline validation:** Flag weak or invalid inputs (like `Password1!`) right at the field instead of after submit.
  - **3. Chunking:** Group long codes, keys, and suggested passwords into 3–4 char blocks (`k9p2-m4vx-7qdn`). **4. Closure:** Use the field outline itself as the progress/strength meter instead of extra Weak/Strong badges. **5. Continuity:** Keep monospace/tabular widths so masked dots morph smoothly into typed letters with zero shift.
  - **6. Redundancy gain:** Pair subtle optional micro-sound or haptics with visual feedback (respecting OS mute/consent). **7. Materiality:** Surface texture or frosted blur must signal real function (like privacy glass over secret fields), never pure decoration. **8. Anthropomorphism:** Restrained real-world cues (like eyes looking away on password reveal), never noisy mascots blocking work. Keep **Delete physically far from Save**.
- **Numbers & filters:** Group labels, values, and units at reading size with `tabular-nums` (right-aligned in tables). Reconcile totals when filters change; show onset markers when a metric shifted; only color-highlight genuine baseline wins in comparison tables.
- **Controls (all 8 states):** default, hover, focus-visible, active, disabled (`opacity: 0.55` + `cursor: not-allowed` + native `disabled`), loading (spinner after 150–300ms, kept >=300ms), error, empty.
- **Visual choice buttons:** Preview the actual difference directly on each labeled button. Restore choices, focus, and scroll position.
- **Forms & tables:** Constant border width (`outline` for focus, never border-width jump), matching input/button heights (44–52px marketing, 32–40px app with 44px hit target), `min-height: 1lh` reserved for helper/error text, never block paste, failed submit focuses first invalid field. Tables use horizontal rules only (no outer card) and restack or pin the primary column on mobile.
- **Silent success:** Do not fire celebratory toasts when the UI already visibly shows the result; reserve toasts for errors and off-screen effects.
