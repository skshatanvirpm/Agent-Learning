# Progress Tracker

> Read this file first when resuming after a gap. Resume from **Next step** — don't ask where we were.

## Current status
- **Current pillar:** 1 — The LLM Call
- **Current pillar stage:** Pillar 1 formal quiz Attempt 1 scored 62/100; weak-area re-teach and focused re-quiz required
- **Current sub-pillar:** 1.6 — Prompting as programming **CLEARED**
- **Next step:** Tanveer answers the five-question focused re-quiz on state, message split, temperature 0, deterministic allocation, and failure controls → score → begin code only if overall gate clears ≥80%

## Standing preferences (Tanveer)
- After EVERY section/sub-section, ask first-principles check questions ("What is this? Explain it to me") before moving on. These are informal checks; the formal quiz-master gate still runs at pillar end.
- All lessons/doubts/debriefs must be stored in curriculum/*.md — at the end of the curriculum they will be compiled into a book.
- Present every lesson as an **inverted pyramid**: must-know conclusion and 80/20/JTBD first; then mechanism and architecture; then production implications, failure modes, and optional depth; exercises/checks last.
- Teach Tanveer as the end-to-end technical owner—not only a PM: requirements, architecture, coding with AI, testing, DevOps, cloud deployment, security, operations, and user delivery.
- AI-assisted code must never remain a black box. Tanveer must understand the architecture, explain the code, run/test it, and learn to modify and debug it.

## Pillar tracker

| Pillar | Taught | Doubts cleared | Quiz score | Status |
|--------|--------|----------------|------------|--------|
| 1 — LLM Call | 1.1–1.6 taught | Weak areas: state handoff, prompt scope, temp 0, failure controls | 62/100 | 🟠 Re-teach/re-quiz |
| 2 — Structured Output | – | – | – | ⚪ Not started |
| 3 — Tools | – | – | – | ⚪ Not started |
| 4 — State | – | – | – | ⚪ Not started |
| 5 — Nodes & Edges | – | – | – | ⚪ Not started |
| 6 — Conditional Routing | – | – | – | ⚪ Not started |
| 7 — Memory & Persistence | – | – | – | ⚪ Not started |
| 8 — Human-in-the-Loop | – | – | – | ⚪ Not started |
| 9 — Evals & Observability | – | – | – | ⚪ Not started |
| 10 — Software Engineering | – | – | – | ⚪ Not started |
| 11 — Application Architecture & UX | – | – | – | ⚪ Not started |
| 12 — DevOps & Cloud | – | – | – | ⚪ Not started |
| 13 — Security, Operations & Delivery | – | – | – | ⚪ Not started |

## Session log

| Date | Pillar / Sub-pillar | Quiz score | What was built | Next step |
|------|--------------------|-----------|----------------|-----------|
| 2026-07-18 | Workspace setup + started 1.1 | – | Full scaffold, 6 sample docs, lesson 1.1 written | Tanveer's doubts on 1.1 → teach 1.2 |
| 2026-07-18 | 1.1 exercise done + "weights" doubt cleared | – | Exercise debrief + weights addendum added to pillar-1 lesson file | Tanveer answers 1.1 check questions → 1.2 |
| 2026-07-19 | 1.1 check questions CLEARED (2 corrections: weight ≠ pattern; grounded generation ≠ retrieval). Taught 1.2 Statelessness | – | 1.2 lesson appended to pillar-1 file | Tanveer answers 1.2 checks → 1.3 |
| 2026-07-19 | 1.2 CLEARED (Q3 answered by tutor — previews state; cost intuition confirmed). Taught 1.3 Context window | – | 1.2 debrief + 1.3 lesson appended | Tanveer answers 1.3 checks → 1.4 |
| 2026-07-19 | 1.3 debriefed: Q1/Q4 ✓, Q2 half (distraction reason taught), Q3 exclusions taught (raw doc; demographics/bias) | – | 1.3 debrief appended | Explain-back on 2 exclusions → 1.4 |
| 2026-07-19 | 1.3 CLEARED (explain-backs correct). Taught 1.4 Messages & roles incl. first API code walkthrough | – | 1.4 lesson appended | Tanveer answers 1.4 checks + message-list draft → 1.5 |
| 2026-07-19 | 1.4 didn't land → RE-TAUGHT JTBD-first (replay problem + who-said-this problem; two-call replay example; noting-sheet analogy) | – | Re-taught 1.4 appended; v1 marked superseded | Tanveer answers 1.4 checks → 1.5 |
| 2026-07-20 | 1.4 CLEARED (Q1✓; Q3 scope-corrected 'one giant prompt' anti-pattern; Q4 injection trap taught; compliance architecture given). Taught 1.5 Temperature | – | 1.4 debrief + compliance architecture + 1.5 lesson appended | Tanveer answers 1.5 checks → 1.6 |
| 2026-07-21 | 1.5 expanded and corrected: JTBD, token-by-token sampling, temperature reshaping, top-p/top-k, repeatability limits, per-node product decisions | – | Replaced short 1.5 with full PM-first lesson + three checkpoints + mini-build experiment | Tanveer answers final 1.5 checks → re-teach weak areas or proceed to 1.6 |
| 2026-07-21 | Learning contract expanded: inverted-pyramid teaching + end-to-end technical ownership | – | Updated durable rules and added production-delivery Pillars 10-13; reformatted 1.5 opening | Tanveer reads 1.5, then answers its checks |
| 2026-07-21 | Began reading 1.5: decision-ready 80/20 + sampling/temperature JTBD | – | No code; Part A taught in chat from the stored lesson | Tanveer answers Part A explain-back questions |
| 2026-07-21 | 1.5 Part A explain-back: sampling nearly ✓; eligibility architecture ✓; ordering and stable-hallucination cause need correction | – | Debrief stored; no code | Focused correction check, then token-by-token mechanism |
| 2026-07-21 | 1.5 Part A core CLEARED; asked deeper temperature JTBD, tuning, and mathematical sampling question | – | Updated lesson for current provider support: newest Anthropic models do not expose tunable temperature; no code | Explain back temperature's remaining JTBD + tuning method + formula meaning |
| 2026-07-21 | 1.5 core understood; temperature-tuning steps explicitly deferred. Taught complete 1.6 Prompting as Programming in one chapter | – | Full inverted-pyramid 1.6 stored: prompt contracts, few-shot, architecture, injection, eval/debug loop, versioning/ops; no project code | 1.6 doubts/checks → formal Pillar 1 quiz incl. deferred 1.5 tuning → then mini-build |
| 2026-07-23 | 1.6 explain-back reviewed: soft-program/JTBD, stable-vs-variable, missing-data, decomposition, and tag-security concepts understood; four production corrections identified | – | Debrief stored; corrected six-block contract, prompt-vs-weights mechanism, regression eval loop, and node/security architecture; no code | Focused 1.6 correction check → formal Pillar 1 quiz |
| 2026-07-23 | 1.6 focused corrections: few-shot mechanism understood; user proposed six-stage upload→LLM→validation→BRE→frontend flow; architecture reconciled | – | Preserved business journey while separating frontend/API, graph nodes, deterministic BRE, checkpoint/interrupt, and customer decision; added stop-prompting decision table; no code | Final architecture/tool-selection explain-back → formal Pillar 1 quiz |
| 2026-07-23 | 1.6 CLEARED: seven-block prompt contract and application-vs-graph boundary correct; schema and graph-memory previews corrected | – | No code; recorded schema enforcement vs validation and graph vs state/checkpointer/interrupt distinctions | Formal Pillar 1 quiz (≥80%) → then mini-build |
| 2026-07-23 | Pillar 1 formal quiz Attempt 1 | 62/100 | No code; scored all 10 answers and stored Pareto re-teach on four high-impact gaps | Five-question focused re-quiz; code remains gated |
| 2026-07-24 | Repository delivery | – | Initialized Git repository, added secret-safe `.gitignore`, and pushed the complete learning workspace to GitHub `skshatanvirpm/Agent-Learning` on `main` | Five-question focused Pillar 1 re-quiz; code remains gated |
