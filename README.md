# Personality

A partitioned `SKILL.md` for AI coding agents covering writing, persuasion, posters, and UI design.

I built this after auditing my own global skills folder and finding 55% to 75% rule overlap across the writing and UI skills I had collected. Two UI skills gave opposite instructions inside the same session, and stacking 400 lines of rules into every prompt made the agent skim past the constraints I cared about.

Instead of keeping ten overlapping skills loaded, `personality` uses a 38-line router (`SKILL.md`). Each task loads one small branch file (31 to 57 lines) and leaves the rest untouched.

## How it works

Writing an email loads `SKILL.md` and `writing/emails-and-dms.md`. That is 76 lines total, with zero frontend or essay rules sitting in your context window.

When you ask the agent to shorten text or write a tagline, it cuts repeated ideas instead of swapping English for arrows and middle dots or dropping units beside numbers (`80-90% of the work`, never `80-90 work`).

UI work runs in three stages instead of letting one model rush straight to code and grade its own output. First, a separate subagent inspects existing code (even on a half-baked app), asks intention-check questions, and writes local `.design-docs/` for your approval. Once you approve them, the builder implements the UI. Alongside it, a separate adversarial QA subagent attacks scrollbars, resize breakpoints, 200% zoom, button wrapping, hit areas, and UAT flows in a fix loop until it signs off. Local `.design-docs/` and QA reports stay untracked and are never committed to git unless you ask.

```mermaid
flowchart LR
    ROUTER["SKILL.md (38 lines)"]

    subgraph WRITING["writing/ (load 1 file)"]
        W1["emails-and-dms.md (38L)"]
        W2["posts-and-essays.md (38L)"]
        W3["web-and-ux-copy.md (38L)"]
        W4["persuasion-and-rhetoric.md (31L)"]
        W5["core-unslop.md (57L)"]
        W6["agent-docs.md (40L)"]
    end

    subgraph DESIGN["design/ (3-stage UI pipeline)"]
        D1["Step 1 subagent: philosophy-and-journey.md (55L)"]
        D2["Step 2 builder: core-craft.md (40L) + page-and-app-patterns.md (41L)"]
        D3["Step 3 adversarial sidecar: qa-uat-and-details.md (53L)"]
        D4["review-and-steer.md (39L)"]
        D5["posters-and-visuals.md (36L)"]
        D1 --> D2
        D2 <--> D3
    end

    ROUTER --> WRITING
    ROUTER --> DESIGN
```

## Install

Using the open skills CLI (works with Claude Code, Cursor, Codex, OpenCode, and Antigravity):

```bash
npx skills add Pratham-Solanki911/personality-skill --skill personality
```

Or clone the repo and copy `skills/personality/` into your agent's skills directory:

| Tool | Destination |
|---|---|
| Claude Code | `~/.claude/skills/personality/` |
| OpenCode | `~/.config/opencode/skills/personality/` |
| Antigravity / Gemini | `~/.gemini/config/skills/personality/` |
| Project-local (any agent) | `.agents/skills/personality/` |

## File map

| File | Lines | What it covers |
|---|---:|---|
| [SKILL.md](skills/personality/SKILL.md) | 38 | Five universal rules (truth over polish, input mode, quote and prompt-injection protection, fact-based rewrites, lossless compression) plus the task router |
| [writing/emails-and-dms.md](skills/personality/writing/emails-and-dms.md) | 38 | Cold outreach, DMs, follow-ups, and thread replies |
| [writing/posts-and-essays.md](skills/personality/writing/posts-and-essays.md) | 38 | Pre-draft platform and format gate, fold budgets, hook psychology, and essay pacing |
| [writing/web-and-ux-copy.md](skills/personality/writing/web-and-ux-copy.md) | 38 | Swap test, claim substantiation with `[NEED: ...]` markers, button and error microcopy, Seven Sweeps |
| [writing/persuasion-and-rhetoric.md](skills/personality/writing/persuasion-and-rhetoric.md) | 31 | High-stakes pitches, executive presence, status calibration, and narrative pull under strict truth guardrails |
| [writing/core-unslop.md](skills/personality/writing/core-unslop.md) | 57 | Quote protection, Build-a-Writer, first- and second-generation AI tells, lossless compression, and self-adversarial audit |
| [writing/agent-docs.md](skills/personality/writing/agent-docs.md) | 40 | Writing `SKILL.md` and `AGENTS.md` files with progressive disclosure, context pointers, leading words, and no-op pruning |
| [design/philosophy-and-journey.md](skills/personality/design/philosophy-and-journey.md) | 55 | Step 1 pre-code subagent: codebase inspection, intention questions, behavioral diagnosis, ethics gate, and local `.design-docs/` |
| [design/core-craft.md](skills/personality/design/core-craft.md) | 40 | Four surface modes, CSS and accessibility floor, OKLCH palettes, type hierarchy, motion timing, and anti-slop refusals |
| [design/page-and-app-patterns.md](skills/personality/design/page-and-app-patterns.md) | 41 | Material-first slots, hero fold rules, non-eyebrow openings, dashboards, 8-state controls, and Charles Liu's 8 calm feedback laws |
| [design/qa-uat-and-details.md](skills/personality/design/qa-uat-and-details.md) | 53 | Step 3 adversarial sidecar subagent: scrollbars, resize and 200% zoom, button alignment and hit areas, stress fixtures, and UAT |
| [design/review-and-steer.md](skills/personality/design/review-and-steer.md) | 39 | Six-axis pre-emit critique, steering verbs (`bolder`, `quieter`, `distill`, `harden`, `polish`), and earned delight checks |
| [design/posters-and-visuals.md](skills/personality/design/posters-and-visuals.md) | 36 | Choosing HTML/SVG vs. image generation, poster and carousel layout rules, and full-res plus 360px mobile feed checks |

## Sources and credits

I distilled and rewrote ideas from these open-source skills and references:

- Writing and agent docs: `blader/humanizer`, `hardikpandya/stop-slop`, `coreyhaines31/marketingskills`, `mattpocock/skills` (`writing-for-agents`), `softaworks/agent-toolkit` (`writing-clearly-and-concisely`), `owainlewis/agent-skills` (`compress`), and William Strunk Jr.
- UI craft, psychology, and QA: `pbakaus/impeccable`, `Nutlope/hallmark`, `Leonxlnx/taste-skill`, `vercel-labs/web-interface-guidelines`, `jakubkrehel/skills`, `rastian/behavioral-design-skills`, `anthropics/skills` (`canvas-design`, `webapp-testing`), `nicobailon/visual-explainer`, `charlie947/social-media-skills`, `ooiyeefei/ccc` (`uat-testing`), and Charles Liu's 8 calm feedback rules.

## License

MIT
