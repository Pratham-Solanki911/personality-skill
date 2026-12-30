<p align="center">
  <img src="assets/hero-banner.png" alt="Personality Skill — 38-line router for human writing and crafted UI" width="100%" />
</p>

If you keep installing trending `SKILL.md` files and wondering why your coding agent still writes stiff copy or builds generic purple-gradient UIs, your skills are probably fighting each other.

I audited my own global skills folder and found 55% to 75% rule overlap across the writing and design skills I had collected. Two UI skills were giving opposite instructions in the same session, and dumping 400+ lines into every turn meant the model skimmed past the rules that mattered.

`personality` fixes that with one 38-line router (`SKILL.md`). Each task pulls in only the single 31 to 57 line file it actually needs, and leaves the rest out of your context window.

## Install in 10 seconds

Works with Claude Code, OpenCode, Antigravity, Cursor, and Codex:

```bash
npx skills add Pratham-Solanki911/personality-skill --skill personality -g -a '*'
```

That installs globally across every supported agent. To pick specific ones, swap `-a '*'` for `-a claude-code cursor codex`.

Prefer copying it yourself? Clone the repo and drop `skills/personality/` into your skills folder:

- Claude Code: `~/.claude/skills/personality/`
- OpenCode: `~/.config/opencode/skills/personality/`
- Antigravity / Gemini: `~/.gemini/config/skills/personality/`
- Any single repo: `.agents/skills/personality/`

## What happens when you use it

**Writing stays light and sounds like a person.** Ask for an email and the agent loads `SKILL.md` plus `writing/emails-and-dms.md` (76 lines total, zero UI bloat). Ask for a post and it checks the platform and format first so you do not get a 600-word essay when you wanted a tight X post with a visual. Ask it to shorten text or write a tagline and it cuts filler instead of replacing words with arrows, middle dots, or broken stats like `80-90 work`.

**Every `.md` branch can also run as its own agent (Studio Mode).** On routine tasks, one agent loads one file and ships fast. On high-stakes pitches, public posts, posters, or UI screens, spawn each matching branch as its own isolated subagent in a Creator and Blind Critic loop (the critic gets only the output and facts, never the creator's rationale) so weak ideas get broken and rebuilt before you ever see them.

**UI work stops rushing straight into code.** Instead of one context guessing what you meant and praising its own output, `personality` splits design into three calm steps:

<p align="center">
  <img src="assets/ui-pipeline.png" alt="3-stage UI pipeline: Philosophy subagent, Builder, and Adversarial QA sidecar" width="100%" />
</p>

Even on an existing or half-baked app, Step 1 inspects what is already there and asks if it matches what you intended before writing local `.design-docs/`. Step 3 loops as an adversarial sidecar checking scrollbars, resize breakpoints, 200% zoom, button wrapping, hit areas, and real UAT flows until everything passes. None of those planning or QA files get committed to git unless you ask.

## Inside `skills/personality/`

The router sits at the top, with 6 writing files and 6 design files underneath:

<details>
<summary><strong>Browse all 13 files and exact line counts</strong></summary>

| File | Lines | What it handles |
|---|---:|---|
| [SKILL.md](skills/personality/SKILL.md) | 38 | Five universal rules (truth over polish, input mode, quote protection, fact-based rewrites, lossless compression) and the task router |
| [writing/emails-and-dms.md](skills/personality/writing/emails-and-dms.md) | 38 | Cold outreach, DMs, follow-ups, and thread replies |
| [writing/posts-and-essays.md](skills/personality/writing/posts-and-essays.md) | 38 | Platform and format check, fold budgets, hook psychology, and essay pacing |
| [writing/web-and-ux-copy.md](skills/personality/writing/web-and-ux-copy.md) | 38 | Swap test, sourced claims with `[NEED: ...]` markers, buttons, errors, and Seven Sweeps |
| [writing/persuasion-and-rhetoric.md](skills/personality/writing/persuasion-and-rhetoric.md) | 31 | High-stakes pitches, executive presence, status calibration, and narrative pull under strict truth guardrails |
| [writing/core-unslop.md](skills/personality/writing/core-unslop.md) | 57 | Quote protection, Build-a-Writer, first- and second-generation AI tells, lossless compression, and self-adversarial audit |
| [writing/agent-docs.md](skills/personality/writing/agent-docs.md) | 40 | Writing `SKILL.md` and `AGENTS.md` files with progressive disclosure, context pointers, and no-op pruning |
| [design/philosophy-and-journey.md](skills/personality/design/philosophy-and-journey.md) | 55 | Step 1 pre-code subagent: code inspection, intention check, behavioral diagnosis, ethics gate, and local `.design-docs/` |
| [design/core-craft.md](skills/personality/design/core-craft.md) | 40 | Four surface modes, CSS and accessibility floor, OKLCH palettes, type scale, motion timing, and anti-slop refusals |
| [design/page-and-app-patterns.md](skills/personality/design/page-and-app-patterns.md) | 41 | Material-first slots, hero fold rules, non-eyebrow openings, dashboards, 8-state controls, and Charles Liu's 8 calm feedback laws |
| [design/qa-uat-and-details.md](skills/personality/design/qa-uat-and-details.md) | 53 | Step 3 adversarial sidecar: scrollbars, resize and 200% zoom, button alignment and hit areas, stress fixtures, and UAT |
| [design/review-and-steer.md](skills/personality/design/review-and-steer.md) | 39 | Six-axis pre-emit critique, steering verbs (`bolder`, `quieter`, `distill`, `harden`, `polish`), and earned delight checks |
| [design/posters-and-visuals.md](skills/personality/design/posters-and-visuals.md) | 36 | Picking HTML/SVG vs. image generation, poster and carousel craft, and full-res plus 360px mobile feed checks |

</details>

## Credits

I pulled and rewrote the sharpest ideas from a lot of great open-source work:

- **Writing and agent docs:** `blader/humanizer`, `hardikpandya/stop-slop`, `coreyhaines31/marketingskills`, `mattpocock/skills` (`writing-for-agents`), `softaworks/agent-toolkit` (`writing-clearly-and-concisely`), `owainlewis/agent-skills` (`compress`), and William Strunk Jr.
- **UI craft, psychology, and QA:** `pbakaus/impeccable`, `Nutlope/hallmark`, `Leonxlnx/taste-skill`, `vercel-labs/web-interface-guidelines`, `jakubkrehel/skills`, `rastian/behavioral-design-skills`, `anthropics/skills` (`canvas-design`, `webapp-testing`), `nicobailon/visual-explainer`, `charlie947/social-media-skills`, `ooiyeefei/ccc` (`uat-testing`), and Charles Liu's 8 calm feedback rules.

MIT License. Fork it, trim it, and make it yours.
