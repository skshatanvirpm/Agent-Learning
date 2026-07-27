# Progress Tracker

> Read this file first when resuming after a gap. Resume from **Next step** — don't ask where we were.

## Current status
- **Current pillar:** 2 — Structured Output
- **Current pillar stage:** Ready to begin teaching
- **Current sub-pillar:** 2.1 — Why prose is not parseable
- **Next step:** Teach 2.1 using the live Pillar 1 output to show why application code needs named fields and enforceable structure rather than free-form text

## Standing preferences (Tanveer)
- After EVERY section/sub-section, ask first-principles check questions ("What is this? Explain it to me") before moving on. These are informal checks; the formal quiz-master gate still runs at pillar end.
- Store each pillar's lessons, doubts, debriefs, and revision guide under `curriculum/pillar-<number>/` — at the end of the curriculum they will be compiled into a book.
- Present every lesson as an **inverted pyramid**: must-know conclusion and 80/20/JTBD first; then mechanism and architecture; then production implications, failure modes, and optional depth; exercises/checks last.
- Teach Tanveer as the end-to-end technical owner—not only a PM: requirements, architecture, coding with AI, testing, DevOps, cloud deployment, security, operations, and user delivery.
- AI-assisted code must never remain an architectural black box. Tanveer must understand and explain component JTBD, data flow, decisions, tests, failures, and operations; Codex writes and tests the code.
- Tanveer is starting Python from zero beyond `Hello, World!` and does not want syntax-level coding instruction. Define technical concepts in plain language; explain syntax only when explicitly requested.
- Optimize for fast, durable learning: use 5–10 concise questions per section (maximum two sub-questions per question), repair only failed concepts, defer optional depth to a parking lot, and use 1-day/3-day/7-day active recall.
- Treat 80% demonstrated understanding as sufficient to proceed; consolidate the remainder through the gate-approved mini-build rather than pursuing theoretical perfection first.
- Default pace for a three-hour daily plan: 5–7 focused days per normal pillar and 8–10 days for implementation-heavy pillars.

## Pillar tracker

| Pillar | Taught | Doubts cleared | Quiz score | Status |
|--------|--------|----------------|------------|--------|
| 1 — LLM Call | 1.1–1.6 taught | Cleared after focused re-quiz and live mini-build | 89/100 | ✅ Complete |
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
| 2026-07-24 | Learning-process optimization | – | Added the three-hour study cadence, lean three-question checks, targeted correction, spaced recall, depth parking lot, and pace targets to `CLAUDE.md`; added repository-level `AGENTS.md` for Codex | Five-question focused Pillar 1 re-quiz; code remains gated |
| 2026-07-25 | Learning-format refinement | – | Made concise first-principles/Pareto lessons mandatory and standardized each section to 5–10 questions with at most two sub-questions each | Five-question focused Pillar 1 re-quiz; code remains gated |
| 2026-07-25 | Pillar 1 focused re-quiz started | Pending | Delivered five concise questions covering only the weak areas from Attempt 1; no code | Tanveer submits answers → score against 80% gate |
| 2026-07-25 | Pillar 1 focused re-quiz Attempt 2 — CLEARED | 89/100 | No code; state, message split, temperature 0, responsibility allocation, and failure-chain understanding verified | Choose API provider → Tanveer types Pillar 1 extraction mini-build |
| 2026-07-25 | Learning sequence decision | – | Chose a thin slice of the real BT product: complete the Pillar 1 extraction mini-build now, then harden the same slice in Pillar 2; avoid both a throwaway project and the premature full product | Choose API provider → 60–90 minute lender/rate extraction mini-build |
| 2026-07-26 | Pillar 1 mini-build provider selection | – | Selected OpenAI and the Responses API; verified Python 3.14 is present and the required SDK packages are not yet installed; no project code written | Tanveer completes secret-safe local setup, then types the first extraction call |
| 2026-07-26 | Pillar 1 active-recall summary review | – | Reviewed all seven recalled topics; repaired LLM mechanism, statelessness, context-window, temperature, prompt-control, and regression-eval wording; recorded missing state/deterministic-shell/few-shot/failure-chain concepts | Complete secret-safe OpenAI setup, then type the Pillar 1 extraction mini-build |
| 2026-07-26 | Pillar 1 mini-build Python foundation 0.1 | – | Reset implementation teaching to complete-beginner level; introduced terminal, Python file/interpreter, package, API, API key, virtual environment, and the first thin-slice boundary; no project code written | Tanveer runs the four explained setup commands and answers five foundation checks |
| 2026-07-26 | Pillar 1 mini-build JTBD clarification | – | Defined synthetic test data and separated the jobs of Python coordination, the API gateway, model inference, extracted results, and terminal output; no project code written | Tanveer explains the flow back, then begins the environment setup commands |
| 2026-07-26 | Pillar 1 mini-build JTBD explain-back | 4/5 concepts | Python/API/model allocation and terminal MVP choice understood; corrected synthetic-data provenance and developer-known ground truth versus model knowledge | Two-question focused correction check, then environment setup |
| 2026-07-26 | Pillar 1 mini-build JTBD correction — CLEARED | 2/2 | Correctly assigned ground truth to the developer/test system and rejected copying a specific real customer's document; refined “trained” to “created/generated” synthetic data | Begin terminal navigation with `cd` and verify location with `pwd` |
| 2026-07-26 | Pillar 1 mini-build architecture preview | – | Mapped the project folder and eight conceptual sections of the first Python file; separated prompt, variable input, secret, model context window, remote model, and response; no project code written | Tanveer completes five architecture checks, then begins terminal navigation |
| 2026-07-26 | Pillar 1 mini-build architecture explain-back | 3/5 concepts | API-key separation, context-window ownership, and Python-orchestrator/prompt distinction understood; repaired external data→read instruction→runtime variable flow and the one-file learning rationale | Two-question focused architecture re-check, then terminal navigation |
| 2026-07-26 | Pillar 1 mini-build architecture re-check — CLEARED | 2/2 | Correctly traced Python read/send, LLM interpretation/response, Python runtime storage, and the one-file-to-modular evolution rule | Run `cd` and `pwd`, then create the virtual environment |
| 2026-07-26 | PDF/OCR responsibility clarification | – | Distinguished digital PDFs, scanned PDFs, PDF parsing, OCR/vision, LLM field interpretation, and three valid ingestion architectures; confirmed OpenAI PDF inputs can include extracted text plus page images | Two focused checks, then return to the text-based Pillar 1 mini-build |
| 2026-07-26 | Python file-reading mechanism taught | – | Introduced the first concrete Python pattern: `with open` → read-only UTF-8 file connection → `.read()` → runtime string variable → automatic close → terminal print; no project code written by tutor | Tanveer answers five line-level checks, then types and runs the file-reading code |
| 2026-07-26 | Learning mode corrected + runtime data flow taught | – | Replaced syntax-learning/user-typing expectation with Codex-written/tested code and Tanveer conceptual ownership; mapped storage, filesystem, OS, Python process, RAM, file handle, bytes, decoding, string, and variable through the full API round trip | Tanveer answers five conceptual checks; Codex then implements the Pillar 1 mini-build |
| 2026-07-26 | Prompt persistence clarification | – | Distinguished the prompt's persistent definition on SSD/source control, runtime value in Python RAM, transmitted API request, and per-call model context; selected embedded prompt text for the one-file mini-build | Focused prompt-lifecycle explain-back, then Codex implements the mini-build |
| 2026-07-26 | Project-folder architecture review | – | Confirmed `project/` already contains dependencies, synthetic inputs, and `src/`; recommended retaining one implementation root instead of adding ambiguous sibling `project_1/` | User confirms retaining `project/` or explicitly requests a restructure |
| 2026-07-26 | Pillar 1 mini-build implementation prepared | – | Switched dependency to OpenAI; created ignored `.env`, safe `.env.example`, and one-file Responses API extraction program; installed SDK in `.venv`; compilation, secret-ignore, missing-key, document-read, request-shape, and fake-response tests passed; no live API call made | Tanveer adds key privately to `.env`; Codex runs live call and checks lender/rate against ground truth |
| 2026-07-26 | Pillar 1 mini-build live run — PASSED | Ground truth 2/2 | OpenAI Responses API returned `MUTHOOT FINCORP LIMITED` and `21.50% per annum`, exactly matching the synthetic statement; secret remained in ignored `.env` | Five-question conceptual debrief → close Pillar 1 and begin Pillar 2 |
| 2026-07-26 | Project inventory JTBD review | – | Classified active runtime files, generated `.venv`/`__pycache__`, future `src/nodes`/`src/tools` scaffolds, six synthetic inputs, secret/template configuration, dependency manifest, and accidental `Untitled` note | Tanveer reviews inventory, then completes the five-question live mini-build debrief |
| 2026-07-26 | Program execution and RAM lifecycle taught | – | Explained terminal→OS→Python process startup, bytecode preparation, selective imports/constants/runtime values, API round trip, process cleanup, and why the whole project is not loaded into RAM | Tanveer runs or traces one execution, then completes five conceptual checks |
| 2026-07-26 | Exact model-visible request explained | – | Separated stable `instructions`, variable tagged document `input`, non-text API controls, gateway-only API key, and local data that is never sent | Tanveer explains which two text blocks enter model context, then completes the mini-build debrief |
| 2026-07-26 | Mini-build failure-handling boundary identified | – | Confirmed current script handles missing key/API errors and soft `not_found`, but lacks schema, factual/evidence validation, retry/escalation, and regression evals; distinguished runtime controls from offline evals | Close Pillar 1 integration scope, then begin Pillar 2 reliability layer |
| 2026-07-26 | Pillar 1 — COMPLETE | 89/100 | Completed 1.1–1.6, conceptual corrections, OpenAI one-call mini-build, offline safety tests, live 2/2 ground-truth extraction, and failure-boundary review | Begin Pillar 2.1 — Why prose is not parseable |
| 2026-07-26 | Pillar 1 revision audit | – | Confirmed the 1,747-line full chapter contains all lessons and corrections; created `curriculum/pillar-1/pillar-1-revision.md` with final mental models, mini-build architecture, failure boundaries, ten recall questions, and 1/3/7-day revision schedule | Use the revision file for recall; begin Pillar 2.1 |
| 2026-07-26 | Curriculum folder reorganization | – | Moved the full Pillar 1 chapter and revision guide into `curriculum/pillar-1/`; updated durable references for one-folder-per-pillar organization | Create `curriculum/pillar-2/` when Pillar 2.1 teaching begins |
| 2026-07-26 | Pillar 2 curriculum folder created | – | Added tracked `curriculum/pillar-2/` with the planned full-chapter and revision-file structure | Start section 2.1 in a new chat |
| 2026-07-27 | Curriculum navigation and GitHub delivery | – | Added `curriculum/README.md`, verified one-folder-per-pillar structure and reading order, and prepared all required non-secret files for GitHub | Start Pillar 2.1 in a new chat |
