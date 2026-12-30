# Core Unslop & Voice

Synthesized from `humanizer`, `stop-slop`, and `copywriting/ai-tells`. Use for editing any prose or verifying a draft before shipping.

## 1. Protect First (Overrides All Style Rules)

- Copy direct quotations character-for-character, including quote marks.
- Preserve claims, citations, names, dates, rankings, deadlines, and the difference between **cause vs. correlation**, **plan vs. promise**, and **attempt vs. result**.
- Keep disputed conclusions verbatim during a style pass; save objections for a fact-check.
- If given a writing sample, extract its sentence length, punctuation, capitalization, and vocabulary privately — it overrides defaults. Keep odd details, slang, and self-corrections.
- Leave informal chats/rants alone unless 2+ unrelated tells stack or chatbot residue slipped in.

## 2. Build a Writer (When Drafting From Scratch)

Stripping tells alone yields clean, flat prose. Answer silently before drafting:
1. **Who is writing** and what do they know cold? Give those sections the most words.
2. **What bores them or sits outside scope?** Compress or cut it. Equal section length is a tell (**uneven density** beats perfect balance).
3. **What arguable opinion costs them something?** ("Most onboarding checklists are busywork" > "We value simplicity.")
4. **What fails the cut-a-third test?** Cut it now.

## 3. Structural Tells (Fix Shape Before Words)

| Tell | Positive Fix |
|---|---|
| **Contrast reveal** ("Not X, it's Y", "Less X, more Y") | State Y directly with its concrete reason. Keep only a genuine correction where both halves inform. |
| **Negation list** ("No X, no Y, no Z") | Describe what actually happens in order. State at most one real absence near a CTA ("No card required"). |
| **Trailing pile-on** (claim + comma + `-ing` / extra benefits) | Stop the sentence at the main claim. Give a second real fact its own sentence. |
| **Staged run-up & self-Q&A** ("Here's the thing:", "The result? 3x", "The best part:") | Cut the drumroll; open on the answer. |
| **False agency** ("the complaint becomes a fix", "data tells us", "decisions emerge") | Name the human actor doing the verb, or use "you". |
| **Narrator-from-a-distance** ("Nobody designed this", "People tend to") | Put the reader in the room ("You don't sit down and..."). |
| **Arguing with no one** ("I'm not saying...", "Some might say...") | Delete strawmen; keep only real tradeoffs the reader faces. |
| **Dodge verbs & passive voice** ("serves as", "boasts", "mistakes were made") | Use `is`/`has` or the direct actor + verb ("We charged you twice"). |
| **Forced triads & stacked fragments** ("Fast, secure, scalable." / "Simple. Done.") | Use the real count (1, 2, or 4). Cap fragments and triads at 1 per section. |
| **Em-dash crutch & Wh- openers** ("What makes this hard is...") | Use periods, commas, or parentheses (zero em-dashes in short copy). Lead with subject or verb. |
| **Chatbot & meta residue** ("Great question!", "In this essay we'll...", heading repeated in line 1) | Start directly with the substance. |

## 4. Second-Generation Tells (Catch After Unslopping)

- **Wisdom-shaped sentences:** "Speed is a feature." -> Replace with the concrete fact or delete.
- **Tidy closers, mirror conclusions & pull-quotes:** "That's the real win." / final paragraph restating the opener -> End on the last real detail or next action. If it sounds like a pull-quote, rewrite it.
- **Metronomic rhythm & fake symmetry:** Keep sentence-length variance (`stdev > 4 words` over any 10 sentences; never 3 identical-length sentences in a row). Real arguments are lopsided — avoid equal-length pro/con halves.
- **Omniscient casual:** Chatty voice that never admits a limit -> state honest scope and who it is not for.
- **Vocabulary placeholders:** Replace *delve, robust, seamless, leverage, utilize, pivotal, tapestry, landscape, streamline, empower, elevate, cutting-edge, game-changer* and stacked adverbs (*truly, genuinely, simply, actually, really*) with the underlying number, mechanism, or step. Keep literal technical terms (`robust algorithm`) and honor `// keep: <reason>` escapes.

## 5. Lossless Compression & Taglines (Strunk + `compress`)

When asked to shorten, tighten, or compress human prose or taglines, **compress ideas, never grammar or meaning**:
- **Zero symbol-shorthand slop:** Never replace English verbs or clauses with arrows (`→`, `->`), middle dots (`•`, `·`), or pipe/slash chains (`Fast • Simple • Reliable`, `Audit → Fix → Ship`). Write one clean phrase or sentence.
- **Atomic `[number + unit + referent]`:** Treat numbers, their units (`%`, `ms`, `GB`, `hours`), and the noun they measure as one unbreakable unit. Never amputate `%` or context words (`80-90% of the work`, never `80-90 work`; `99.9% label-reading accuracy`, never `99.9% accuracy`).
- **Keep natural speech (no caveman prose):** Cut repeated points, preambles, and weak verbs (Strunk: *omit needless words*, *positive form*, *keep related words together*, *put the emphatic word last*). Never drop `of`, `the`, `%`, or verbs if the sentence stops reading aloud naturally.
- **Taglines:** Carry **1 concrete subject + 1 sharp claim** in plain speech (`Invoices that chase themselves`), never a dot-separated or arrow-chained list of buzzwords.
- **Lossless Cut Test:** Compare every shortened line against the original — *"If this word disappears, could a cold reader misread a number, unit, scope, limit, or meaning?"* If yes, restore it immediately.

## 6. Final Gate (Self-Adversarial Audit + 50-Point Check)

1. **Self-adversarial audit:** Ask *"What still sounds obviously AI-generated, or lost meaning/units during tightening?"* Quote at least one remaining tell and fix it (or explicitly confirm none found).
2. **Score 1–10** on **Directness**, **Rhythm**, **Trust**, **Authenticity**, **Density**. Below **35/50**: revise from the facts, then re-check quotes, numbers, units, and causal words ("as", "so", "because").
