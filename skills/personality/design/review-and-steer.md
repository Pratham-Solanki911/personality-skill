# Design Review, Steering & Delight

Synthesized from `hallmark/gates`, `impeccable` (steering + `delight.md`), and `taste-skill`. Load when critiquing, polishing, or steering an interface.

## 1. Pre-Emit 6-Axis Critique (Score 1–5; Any <3 -> Revise First)

| Axis | 3 (Passable) | 5 (Crafted) |
|---|---|---|
| **Philosophy** | Has a clear tone | Makes a design argument a peer could disagree with |
| **Hierarchy** | Needs a second look | Survives the quarter-size squint test |
| **Execution** | 2–3 loose details | Zero Floor/Reflex violations on first render |
| **Specificity** | Fits the category | Could belong to no other product |
| **Restraint** | Keeps one extra ornament | Cut something you liked to sharpen the rest |
| **Variety** | Differs on 3+ structural axes | Breaks free from your previous layouts |

Name the weakest axis and the concrete fix taken before shipping.

## 2. Steering Verbs (Scoped Adjustments)

- **Bolder:** Increase scale contrast, commit one color posture (field/drenched), sharpen type weight extremes; never add noise or decorative effects.
- **Quieter:** Strip redundant borders/shadows/motion, drop accent footprint under 5%, let whitespace and type carry hierarchy.
- **Distill:** Remove secondary containers, duplicate stats, and non-essential controls until every remaining pixel serves the primary job.
- **Harden:** Verify empty/error/loading/long-text/i18n states, mobile `375px` and wide `1920px` caps, keyboard return, and `prefers-reduced-motion`.
- **Polish:** Align button/input heights, audit contrast on colored surfaces, verify `text-wrap: balance`/`pretty`, check heading spacing (`>=2x` above than below), remove orphan grid items.

## 3. Earned Delight Thesis

State in one sentence what the user should feel and why it belongs to *this* product.
- **Where it belongs:** Persuade/Experience -> voice, composition, discovery. Operate/Read -> concentrate at first use, milestone completion, recovery, or mastery; reliability carries routine clicks.
- **Protect repeat users:** Never delay or block the task, never celebrate an ordinary save, never joke over data/money/privacy loss, keep it satisfying on the 100th use, and make sure the UI stays fast and obvious without the flourish.

## 4. Visual Verification Loop (Batched)

Inspect rendered output at desktop (`1280x800` / `1440x900`), wide (`1920x1080`), and mobile (`375px`):
1. **Quarter-size squint:** Regroup scattered text; confirm focal hierarchy reads in 3 seconds.
2. **Full-size inspection:** Check typography breaks, image crops, spacing rhythm, overflow, and contrast.
3. **Interactive pass:** Test primary action, keyboard tab/return, hover/focus states, halfway/reverse transitions, and mobile collapse.
4. **Operate self-check:** Cover the product name — does it immediately read as a clean, working tool of its category (not a costumed artifact)?
5. Batch all fixes into one pass, then run one confirming render check.
