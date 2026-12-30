# Personality Skill

A sparse, partitioned `SKILL.md` system for AI coding agents covering human writing, persuasion, posters, and a 3-stage UI design pipeline.

Most agent skill setups fail for two reasons: overlapping skills contradict each other in context, and giant 400-line instruction files burn tokens on rules the current task never uses. `personality` replaces overlapping writing and UI skills with one **38-line router** (`SKILL.md`) that loads only the single **31 to 57 line branch file** needed for the task in front of the agent.

## Why It Exists

- **Low context load per task:** Drafting an email loads `SKILL.md` (38 lines) + `writing/emails-and-dms.md` (38 lines) = **76 lines total**, with zero frontend or essay bloat in the prompt.
- **No AI writing tells or lossy compression:** Blocks structural tells, second-generation tells, symbol-shorthand slop (`->`, `•`), and unit amputation (`80-90% of the work`, never `80-90 work`).
- **3-stage UI pipeline with isolated subagents:** Enforces a dedicated pre-code Design Philosophy & User Journey subagent before any UI code (even on half-baked apps) and a separate adversarial QA/UAT sidecar subagent that loops against the builder until every scroll, resize, button, and UAT check passes.
- **Local planning docs stay untracked:** Generated `.design-docs/` and temporary QA/UAT reports are never committed to git unless you explicitly ask.

## Architecture

```mermaid
flowchart LR
    ROUTER["SKILL.md (38L Router + Universal Floor)"]

    subgraph WRITING["writing/ (Load 1 Branch)"]
        W1["emails-and-dms.md (38L)"]
        W2["posts-and-essays.md (38L)"]
        W3["web-and-ux-copy.md (38L)"]
        W4["persuasion-and-rhetoric.md (31L)"]
        W5["core-unslop.md (57L)"]
        W6["agent-docs.md (40L)"]
    end

    subgraph DESIGN["design/ (3-Stage UI Pipeline + Visuals)"]
        D1["Step 1 Subagent: philosophy-and-journey.md (55L)"]
        D2["Step 2 Builder: core-craft.md (40L) + page-and-app-patterns.md (41L)"]
        D3["Step 3 Adversarial Sidecar: qa-uat-and-details.md (53L)"]
        D4["review-and-steer.md (39L)"]
        D5["posters-and-visuals.md (36L)"]
        D1 --> D2
        D2 <--> D3
    end

    ROUTER --> WRITING
    ROUTER --> DESIGN
```

## Install

### Option 1: Skills CLI (Claude Code, Cursor, Codex, OpenCode, Antigravity)

```bash
npx skills add Pratham-Solanki911/personality-skill --skill personality
```

### Option 2: Manual Copy

Clone the repo and copy `skills/personality/` into your agent's global skills directory:

| Agent / Tool | Destination Path |
|---|---|
| **Claude Code** | `~/.claude/skills/personality/` |
| **OpenCode** | `~/.config/opencode/skills/personality/` |
| **Antigravity / Gemini** | `~/.gemini/config/skills/personality/` |
| **Project-local (any agent)** | `.agents/skills/personality/` |

## What's Inside (`skills/personality/`)

| File | Lines | Purpose |
|---|---:|---|
| [SKILL.md](skills/personality/SKILL.md) | 38 | Universal 5-rule floor (truth, input mode, quote/injection protection, fact-based rewrites, lossless compression) + task router |
| **Writing** | | |
| [writing/emails-and-dms.md](skills/personality/writing/emails-and-dms.md) | 38 | Cold outreach, DMs, follow-ups, and in-thread replies (subject front-loading, 2-sentence paragraphs, metric-task pairing, single ask) |
| [writing/posts-and-essays.md](skills/personality/writing/posts-and-essays.md) | 38 | Mandatory platform + format ask gate, attention-span fold budgets, 2-line hook psychology, zero bro-etry slop |
| [writing/web-and-ux-copy.md](skills/personality/writing/web-and-ux-copy.md) | 38 | 3-question gate, swap test, claim substantiation with `[NEED: ...]` unlocks, button/error/data microcopy, Seven Sweeps |
| [writing/persuasion-and-rhetoric.md](skills/personality/writing/persuasion-and-rhetoric.md) | 31 | High-stakes pitches, executive presence, status calibration, and narrative gravity (distilled with strict truth/ethics guardrails) |
| [writing/core-unslop.md](skills/personality/writing/core-unslop.md) | 57 | Quote/fact protection, Build-a-Writer, 1st-gen + 2nd-gen tells, lossless compression & tagline rules, self-adversarial audit |
| [writing/agent-docs.md](skills/personality/writing/agent-docs.md) | 40 | Writing `SKILL.md` and `AGENTS.md`: context load vs. cognitive load, context pointers, progressive disclosure, leading words, no-op pruning |
| **Design** | | |
| [design/philosophy-and-journey.md](skills/personality/design/philosophy-and-journey.md) | 55 | Mandatory Step 1 separate subagent: inspects existing/half-baked code, asks intention-check questions, applies behavioral psychology (`SPARK x WANT x AGAIN x CAN`, SUE 4 Forces, 5-point ethics gate), writes untracked `.design-docs/` |
| [design/core-craft.md](skills/personality/design/core-craft.md) | 40 | 4 surface modes (`Persuade`, `Operate`, `Read`, `Experience`), non-waivable CSS/access floor, OKLCH 4-layer palettes, typography, surface ladder, motion physics, anti-slop refusals |
| [design/page-and-app-patterns.md](skills/personality/design/page-and-app-patterns.md) | 41 | Material-first slots, 3-second hero fold, 7 non-eyebrow openings, dashboard patterns, 8-state controls, and Charles Liu's 8 calm micro-interaction laws |
| [design/qa-uat-and-details.md](skills/personality/design/qa-uat-and-details.md) | 53 | Mandatory Step 3 adversarial sidecar subagent: loops against the builder on scrollbars, resize/200% zoom, button wrapping/optical padding/hit areas, stress fixtures, console/network errors, and UAT until `PASS` |
| [design/review-and-steer.md](skills/personality/design/review-and-steer.md) | 39 | 6-axis pre-emit critique (`P/H/E/S/R/V`), steering verbs (`bolder`, `quieter`, `distill`, `harden`, `polish`), earned delight thesis, quarter-size squint checks |
| [design/posters-and-visuals.md](skills/personality/design/posters-and-visuals.md) | 36 | Tool decision matrix (HTML/SVG -> 2x PNG/PDF vs. image generation), 90% visual / 10% text layout craft, carousel architecture, mandatory full-res + `360px` mobile feed inspection |

## Credits & Inspirations

Ideas were distilled and re-expressed from open-source community skills and craft literature:

- **Writing & Agent Docs:** `blader/humanizer`, `hardikpandya/stop-slop`, `coreyhaines31/marketingskills` (`copywriting`, `copy-editing`, `marketing-psychology`), `mattpocock/skills` (`writing-for-agents`), `softaworks/agent-toolkit` (`writing-clearly-and-concisely`), `owainlewis/agent-skills` (`compress`), and William Strunk Jr.
- **UI Craft, Psychology & QA:** `pbakaus/impeccable`, `Nutlope/hallmark`, `Leonxlnx/taste-skill`, `vercel-labs/web-interface-guidelines`, `jakubkrehel/skills`, `rastian/behavioral-design-skills`, `anthropics/skills` (`canvas-design`, `webapp-testing`), `nicobailon/visual-explainer`, `charlie947/social-media-skills`, `ooiyeefei/ccc` (`uat-testing`), and Charles Liu's 8 calm feedback rules.

## License

MIT
