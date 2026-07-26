# Master Curriculum — LangGraph Agent + End-to-End Product Delivery

**Goal:** Learn AI agents from first principles AND become capable of owning a portfolio-grade **Gold Loan Balance Transfer (BT) Origination Agent** end to end: requirements, architecture, implementation, testing, security, deployment, operations, and user delivery.

**Method:** Core agent concepts remain in strict dependency order. Every topic follows the inverted pyramid: **80/20 decision summary + JTBD → definition → first-principles mechanism → architecture/production consequences → deeper detail/analogy → checks**. For each pillar, the order is **teach all sub-pillars → clear doubts and informal checks → formal quiz gate (≥70-80%) → mini-build**. No project code is written before the relevant concepts clear the quiz gate.

**Technical-ownership lens:** At every relevant pillar, connect the concept to five questions: why it exists, where it sits in the architecture, how its implementation works, how it is tested and fails safely, and what it means for deployment/operations. Codex/AI writes and tests the code; Tanveer must be able to explain and defend each component's JTBD, data flow, architectural decisions, tests, failure modes, and operational implications. Teach syntax only when Tanveer explicitly asks.

---

## Pillar 1 — The LLM Call
*The atom everything else is built from.*

- **1.1 What an LLM actually is** — next-token prediction; why it produces language at all; probabilistic ≠ database lookup
- **1.2 Statelessness** — the model remembers nothing between calls; every call is a fresh interview
- **1.3 The context window** — the only "memory" is what you put in the prompt; token limits as a budget
- **1.4 Messages & roles** — system / user / assistant; the message list IS the conversation; why "chat" is an illusion built from replay
- **1.5 Temperature & sampling** — why the same prompt gives different answers; when you want determinism (lending!) vs creativity
- **1.6 Prompting as programming** — instructions, examples (few-shot), constraints; the prompt is your spec

**Mini-build:** One Python/OpenAI Responses API call that extracts lender name + stated interest rate from a synthetic loan statement.

---

## Pillar 2 — Structured Output
*From prose to data your code can trust.*

- **2.1 Why prose isn't parseable** — code needs fields, not sentences
- **2.2 JSON schemas as contracts** — schema = the API agreement between the model and your code
- **2.3 Schema-constrained generation** — asking for JSON vs enforcing JSON (tool-use / response_format / Pydantic)
- **2.4 Validation & retries** — trust nothing; validate, and re-ask on failure
- **2.5 Nulls & "not found"** — teaching the model to say "I don't know" instead of hallucinating a rate

**Mini-build:** Strict JSON extraction `{lender, principal, rate, tenure_months}` from sample docs.

---

## Pillar 3 — Tools / Function Calling
*Letting the model ask your code to do things.*

- **3.1 What a tool call really is** — structured text the model emits; YOUR code executes it
- **3.2 The loop** — request → model emits tool call → your code runs it → result goes back → model continues
- **3.3 Tool definitions as prompts** — name, description, parameters; bad descriptions = wrong tool use
- **3.4 Granularity** — one big tool vs several small ones
- **3.5 Error handling** — what the model sees when a tool fails; retry vs surface
- **3.6 When NOT to use a tool** — deterministic math and rules belong in plain code

**Mini-build:** `calculate_bt_savings` tool that the model invokes with extracted loan terms.

---

## Pillar 4 — State
*The shared file that survives between steps.*

- **4.1 Why state exists** — statelessness forces external memory; someone must carry the facts forward
- **4.2 State as a shared dict** — every step reads it, updates its slice
- **4.3 LangGraph State schema** — TypedDict; typed fields = a contract for the whole graph
- **4.4 Reducers** — what happens when two updates touch the same key (overwrite vs append)
- **4.5 Designing the BT agent's state** — documents in, extraction out, eligibility, savings, offer, human decision

**Mini-build:** `project/src/state.py` — the real state schema for the BT agent.

---

## Pillar 5 — Nodes & Edges
*Assembling steps into a pipeline.*

- **5.1 What a node is** — a function: state in → partial update out
- **5.2 LLM nodes vs plain-code nodes** — not every node needs a model
- **5.3 Sub-agents demystified** — a "sub-agent" is just a node (or subgraph)
- **5.4 START, END, and edges** — wiring the flow
- **5.5 Compile & invoke** — from definition to running graph

**Mini-build:** Linear graph: extract → validate → eligibility → savings. First end-to-end run.

---

## Pillar 6 — Conditional Routing
*Where a pipeline becomes an agent.*

- **6.1 Routing functions** — a function that reads state and returns the next node's name
- **6.2 Branches** — unreadable doc / ineligible / eligible paths
- **6.3 Retry loops** — re-extract with feedback, max attempts, then escalate
- **6.4 The ReAct pattern** — reason → act → observe, as a loop in a graph
- **6.5 Workflow ↔ agent spectrum** — how much routing freedom to give the model (a PM decision!)

**Mini-build:** Three branches + max-2-retry extraction loop.

---

## Pillar 7 — Memory & Persistence
*Surviving beyond a single run.*

- **7.1 Within-run vs across-run** — state lives for one invoke; checkpointing outlives it
- **7.2 Checkpointers** — saving state at every step; SqliteSaver
- **7.3 Threads** — one thread_id = one loan application's history
- **7.4 Long-term memory (concept only)** — cross-thread knowledge; when it matters

**Mini-build:** Add checkpointer; stop mid-run; resume the same application.

---

## Pillar 8 — Human-in-the-Loop
*The regulatory must-have — and your interview talking point.*

- **8.1 What an interrupt is** — checkpoint + pause; the graph literally stops and waits
- **8.2 Why lending demands HITL** — regulation, accountability, high-stakes decisions
- **8.3 Approve / reject** — the basic gate
- **8.4 Edit-then-approve** — human corrects the offer, then it proceeds
- **8.5 Gate placement** — before offer dispatch; where else gates could go

**Mini-build:** Interrupt before the offer node; test approve, reject, edit-then-approve. **Agent complete.**

---

## Pillar 9 — Evals & Observability
*Proving it works — the AI PM's core skill.*

- **9.1 Why you can't unit-test probabilistic software** — same input, different output
- **9.2 Traces** — seeing every step, prompt, and token
- **9.3 Eval-set design** — clean / messy / edge / ineligible cases; 20-30 examples
- **9.4 Metrics** — per-field extraction accuracy; decision accuracy
- **9.5 Failure taxonomy** — categorize misses; find patterns
- **9.6 Mitigations** — thresholds, guardrails, escalation to human

**Mini-build:** Run the full eval set → `results.md` + `failure-analysis.md`. Then: case study + LinkedIn post.

---

## Phase B — From Working Agent to Delivered Product
*The agent is not finished when it works on a laptop. This phase teaches complete technical ownership.*

## Pillar 10 — Software Engineering Foundations

- Repository and package structure; environments and dependency management
- Configuration and secrets; development/test/production separation
- Exceptions, error contracts, logging, and defensive programming
- Unit, integration, end-to-end, and regression tests—including where conventional tests end and LLM evals begin
- Git workflow, review discipline, documentation, and reproducible setup

**Mini-build:** Harden the agent into a clean, testable application package another developer can run.

## Pillar 11 — Application Architecture & User Experience

- System boundaries: UI/API, orchestration graph, deterministic business logic, model provider, persistence
- API contracts, authentication basics, request lifecycle, async/background work, and failure states
- Choosing the thinnest suitable UI/API framework based on user JTBD
- User journeys for upload, review, human approval, status, correction, and audit history

**Mini-build:** Wrap the agent in a usable application interface and complete one realistic user journey.

## Pillar 12 — DevOps & Cloud Deployment

- First principles of processes, ports, environments, containers, compute, storage, and networking
- Cloud architecture choice: managed simplicity versus operational control
- Docker after the local demo; CI/CD; infrastructure and environment configuration
- Secrets management, health checks, migrations, release strategy, rollback, backups, and cost controls
- Development → staging → production promotion

**Mini-build:** Deploy a staging version through a repeatable pipeline, verify it, and rehearse rollback.

## Pillar 13 — Production Security, Operations & Delivery

- Authentication/authorization, PII handling, encryption, retention, audit logs, abuse controls, and threat modelling
- Monitoring model quality, latency, errors, token/cost usage, and business outcomes
- Alerts, incident response, runbooks, support workflow, and continuous evals
- User acceptance testing, release readiness, operating ownership, and handover documentation

**Mini-build:** Production-readiness review + monitored release + runbook + end-user delivery checklist.

---

## Progress Tracker

| Pillar | Taught | Doubts cleared | Quiz score | Status |
|--------|--------|----------------|------------|--------|
| 1 — LLM Call | 1.1–1.4 complete; 1.5 prepared | 1.1–1.4 cleared | – | 🔵 Current (1.5) |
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
