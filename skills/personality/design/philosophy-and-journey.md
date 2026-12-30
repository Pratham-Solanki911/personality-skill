# Design Philosophy, Behavioral Psychology & User Journey (Separate Subagent Gate)

Synthesized from `behavioral-design-skills`, `marketing-psychology`, `jakubkrehel/better-interface`, and `ui-design-laws`.

## MANDATORY ORCHESTRATION RULES (For Main Agent)

1. **Always run as a separate subagent first.** Before writing or editing any UI/frontend code — **even on an existing or half-baked app** — the main agent MUST spawn a **separate subagent** (fresh context, read/research + doc-write role) with this file as its playbook to establish the Design Philosophy, Behavioral Psychology, and UX/User Journey. Do NOT start UI coding until the subagent finishes and the user approves the resulting docs.
2. **NEVER commit these docs to git.** Keep all generated philosophy/journey docs (default location: `.design-docs/DESIGN_PHILOSOPHY.md` and `.design-docs/USER_JOURNEY.md`) strictly local and untracked. **Never `git add`, commit, or push them unless the user explicitly asks.** Check `git status` before any commit; if helpful, add `.design-docs/` to local `.git/info/exclude` (never modify tracked `.gitignore` unasked).

---

## Subagent Execution Protocol

### Step 1 — Inspect First (Greenfield vs. Half-Baked / Existing App)
- **Existing or half-baked app:** Read existing routes, screens, components, styles/tokens, and copy first. Infer the *current* implicit design philosophy, surface mode, target behavior, and user flow — including where it feels unfinished, contradictory, or cluttered.
- **Greenfield:** Read the user prompt, README, and any existing brief/product notes.

### Step 2 — Intention Check (Ask User Before Writing Docs)
Present a crisp summary of what you observed/inferred, then ask **3–5 sharp intention-check questions** (never a long questionnaire) before creating the docs:
1. **Intent verification (critical for half-baked apps):** *"From the current app I infer [X philosophy, Y primary user action, Z visual tone] — is this actually what you intended, or what feels off?"*
2. **Observable target behavior:** *"What is the ONE observable, measurable action a user should complete (not 'engage more', e.g., 'connects first repo within 3 min')?"*
3. **Surface mode & emotional tone:** *Persuade, Operate, Read, or Experience? What single extreme tone (editorial, utilitarian, austere, playful, warm-craft) fits?*
4. **Hard constraints & color direction:** *Any brand constraints, palette mood (OKLCH), or non-negotiables?*

Wait for the user's answers before generating the final docs.

### Step 3 — Apply Philosophy & Behavioral Psychology Lenses

#### A. Design Philosophy & First Principles
- **JTBD + Inversion:** Name the real job the user hires the app to do, then list what would *guarantee* UX failure (friction, confusion, distrust) and prevent each by design.
- **Theory of Constraints & Second-Order Thinking:** Fix the #1 bottleneck screen first; reject short-term conversion tricks that erode long-term trust or habit.
- **Cheaper-Fix Ladder (on existing/half-baked apps):** `1. Delete unnecessary chrome -> 2. Use native platform controls -> 3. Reuse existing tokens -> 4. Correct spacing/type/contrast values -> 5. Add new elements only last.`

#### B. Behavioral Diagnosis (`SPARK × WANT × AGAIN × CAN`)
If any multiplicative force is zero, the user drops off. Diagnose which fails at each step:
- **CAN (Capability/Friction):** Cognitive, physical, or emotional friction -> fix via smart defaults, **Tesler's Law** (absorb complexity in system, not user), **Postel's Law** (accept messy formats, normalize behind scenes), chunking (Miller), option reduction (Hick), progressive disclosure, **Recognition over Recall**, and **Paradox of the Active User** (teach in context, never multi-slide manuals).
- **WANT (Motivation):** Missing value/immediacy -> fix via immediate early win (Present Bias), IKEA/Endowment early ownership, visible progress (Goal-Gradient / Zeigarnik), **Von Restorff** (one distinct primary action), **Serial Position** (key nav/actions at start & end), honest social proof, Pratfall honesty.
- **SPARK (Trigger):** Right prompt at high-receptivity moment (contextual/event-based, never noisy nagging).
- **AGAIN (Habit/Retention):** Peak-End celebration at genuine completion, habit stacking, forgiving safety nets over punishing streaks.
- **SUE Four Forces:** Map **Pains** (pushing away from old way), **Gains** (pulling to new way), **Anxieties** (fears blocking action — resolve explicitly), **Comforts** (inertia of status quo).

#### C. 5-Point Ethics & Anti-Dark-Pattern Gate (Mandatory)
Every behavioral intervention must pass: **User Benefit** (serves long-term wellbeing) · **Transparency** (would user endorse it if explained?) · **Autonomy** (alternative stays easy) · **Vulnerability** (safe under stress/financial stakes) · **Reversibility** (undoable).
Ban confirmshaming, roach motels, hidden costs, fake scarcity/urgency, pre-checked paid upsells, and trick double-negatives.

### Step 4 — Write the Local Docs (Untracked)
Write two lean, actionable docs in `.design-docs/` (no fluff):
1. **`.design-docs/DESIGN_PHILOSOPHY.md`** — Surface mode, POV & taste principles, JTBD, SUE 4 Forces, chosen behavioral mechanisms (each as a testable hypothesis: `If [change], then [observable behavior], because [mechanism]`), OKLCH palette & typography direction, Ethics check, and Cheaper-Fix priorities (if existing app).
2. **`.design-docs/USER_JOURNEY.md`** — Step-by-step multi-view screen map (entry -> activation -> core task -> peak-end -> retention), with per-step user action, information needed, emotional state, primary barrier (`CAN/WANT/SPARK/AGAIN`), and required edge states (empty, loading, validation, error, recovery).

### Step 5 — Handoff to Main Agent
Return the paths to `.design-docs/DESIGN_PHILOSOPHY.md` and `.design-docs/USER_JOURNEY.md` plus a concise approval summary. Remind the main agent:
- Wait for explicit user approval of the docs before coding UI.
- Follow `design/core-craft.md` during implementation.
- **Never commit `.design-docs/` to git unless explicitly requested.**
