# Writing for Agents

Distilled from Matt Pocock's `writing-for-agents` (`SKILL.md` + `SKILL-MECHANICS.md`). Use when creating or editing `SKILL.md`, `AGENTS.md`, `CLAUDE.md`, or referenced docs.

## 1. Context Load vs. Cognitive Load

- **Context load:** Tokens always in the agent's window (skill descriptions, `AGENTS.md` lines). Costs attention every turn whether it fires or not.
- **Cognitive load:** What the human must remember exists.
- **Invocation rule:** Use **model-invoked** (keep `description`) only when the agent or another skill must reach it autonomously. Use **user-invoked** (`disable-model-invocation: true`, 1-line human summary) for manual-only workflows to pay zero context load.

## 2. Context Pointers

A pointer names out-of-context material and states when to open it:
- **Front-load the leading word** where triggering happens.
- **One trigger per distinct branch.** Collapse synonyms that rename the same branch.
- **Cut identity the body already carries.**
- If an agent fails to load a must-have doc, sharpen the pointer wording first; inline the content only if sharpening fails.

## 3. Information Hierarchy & Progressive Disclosure

Place each piece on the lowest rung that still works:
1. **In-file step** — ordered actions every run takes.
2. **In-file reference** — rules consulted on demand across all branches.
3. **Disclosed reference** — separate file behind a pointer, loaded only when that branch fires.

- **Branching test:** Inline what *every* branch needs; push branch-specific rules behind a pointer.
- **Co-locate** a concept's definition, rules, and caveats under one heading.
- **Cure sprawl** by disclosing reference or splitting by sequence (when visible later steps cause the agent to rush the current step).

## 4. Leading Words & Positive Framing

- **Leading words:** Reuse one compact pretrained token (e.g., *tight*, *red*, *floor*) instead of repeating multi-word phrases. It recruits pretrained priors in 1 token and links prompts, docs, and pointers.
- **Prompt the positive:** Negation drags the forbidden concept into attention (*don't think of an elephant*). State the target behavior directly. Keep a prohibition only as a hard guardrail, always paired with the positive target.

## 5. Completion Criteria & Pruning

- **Checkable + exhaustive bounds:** Replace fuzzy bounds ("when understood") with binary observable criteria ("every modified caller listed") so the agent does not rush to later steps.
- **Single source of truth:** One authoritative location per rule. Never duplicate rules across files.
- **Do not cache cheap lookups:** Leave `package.json`, directory layouts, and `--help` to the environment. Document only unwritten conventions, rationale, and gotchas.
- **No-op test:** Delete any sentence the model already obeys by default (delete the whole sentence, don't trim words). Upgrade weak leading words (*thorough* -> *relentless*).
