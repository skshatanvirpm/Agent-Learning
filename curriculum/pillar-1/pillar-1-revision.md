# Pillar 1 Revision — The LLM Call

> Use this file for revision.
> Full lesson history, doubts, corrections, and quiz records: [pillar-1-llm-call.md](pillar-1-llm-call.md).

## Completion evidence

- Formal quiz: **89/100**
- Live OpenAI mini-build: **passed**
- Ground-truth extraction: **2/2**
- Output:
  - Lender: `MUTHOOT FINCORP LIMITED`
  - Interest rate: `21.50% per annum`

---

## The 80/20 summary

An LLM is a probabilistic next-token generator. It uses fixed trained weights plus the current context to rank possible next tokens, selects one, appends it, and repeats.

Therefore:

1. It is not a database and does not retrieve a stored answer.
2. It can generate fluent, confident, incorrect output.
3. It remembers nothing between independent calls.
4. Every fact needed for a call must be supplied in that call's context.
5. The application—not the model—stores state, validates results, applies rules, and handles failures.
6. A prompt is a soft program: it influences behaviour but cannot guarantee correctness.

The production design principle is:

```text
LLM for probabilistic interpretation of unstructured content
+
deterministic code for validation, calculations, rules, routing, and enforcement
```

---

## 1.1 What an LLM is

### JTBD

Interpret language and generate a useful continuation when ordinary deterministic code cannot easily understand the input.

### First-principles mechanism

```text
trained weights + current context
→ scores for possible next tokens
→ probability distribution
→ token selection
→ append selected token
→ repeat until stopping
```

- **Token:** a small unit of text.
- **Weights:** billions of fixed numerical settings learned during training.
- A single weight is not a stored fact or pattern; patterns are distributed across many weights.
- Prompting uses the weights but does not change them.
- Supplying the real document grounds generation, but the model still generates its answer probabilistically.

### Main risk

A correct extraction and a hallucinated extraction can look equally confident. Correctness must be checked outside the model.

---

## 1.2 Statelessness

### JTBD of application-managed state

Carry facts between otherwise independent model calls.

The model does not retain case memory after a call. Its weights are not updated by the prompt.

```text
Call 1 ends
→ model retains no case facts
→ application stores required facts
→ application supplies relevant facts to Call 2
```

Chat history appears continuous because the application stores and resends messages. In an agent workflow, code or LangGraph state carries extracted facts between nodes.

Important distinction:

- **Model memory:** none between independent calls.
- **Application storage:** messages, state, files, databases, checkpoints, or logs.

---

## 1.3 Context window

### JTBD

Define the maximum working material the model can consider during one call.

The context includes:

- system/developer instructions;
- user or variable input;
- replayed history when used;
- documents and tool results supplied to the model;
- space required for the output.

Consequences:

1. Information outside the context is unavailable.
2. More context can increase cost and latency.
3. Irrelevant context creates distraction and competing patterns.
4. Each node should receive only the information required for its job.

For the BT agent:

- Extraction receives the relevant document.
- Eligibility should receive validated fields and applicable rules—not the raw document or irrelevant demographics.
- Deterministic eligibility rules should normally run in Python/BRE rather than an LLM.

---

## 1.4 Messages and roles

### JTBD

Separate stable developer-controlled instructions from variable case-specific input and replayed model output.

| Role/layer | JTBD |
|---|---|
| System/developer instructions | Define the standing job, rules, boundaries, and output contract |
| User/input content | Carry the current document, question, or application data |
| Assistant content | Represent previous model output when conversation history is replayed |

Roles improve instruction clarity and priority. They are not a security boundary. Prompt injection must also be controlled through input handling, least privilege, deterministic validation, tool permissions, and human gates.

In the current OpenAI Responses API mini-build:

- `instructions` contains the stable extraction contract.
- `input` contains the variable statement inside `<document>` tags.

The model sees only what Python explicitly includes in the request. It does not see the whole project, RAM, file paths, other documents, or Python code.

---

## 1.5 Temperature and sampling

### Sampling JTBD

Select the next token from the model's probability distribution.

### Temperature JTBD

Reshape how concentrated or spread out that distribution is before selection.

For temperature `T > 0`:

```text
p(token i) = exp(logit_i / T) / sum(exp(logit_j / T))
```

- Lower temperature concentrates probability on top-ranked tokens.
- Higher temperature gives lower-ranked alternatives more opportunity.
- Temperature does not create truth, repair bad rankings, or measure confidence.
- At temperature zero, providers normally use greedy or near-greedy selection of the top-ranked token.
- If the wrong token is ranked first, temperature zero can repeat a stable hallucination.
- Exact repeatability is not guaranteed because provider infrastructure and model implementations can vary.

`top_p` is another sampling control: it restricts selection to the smallest group of tokens whose cumulative probability reaches a chosen threshold.

Decision rule:

- Extraction: prefer low variability, then validate.
- Customer wording: moderate flexibility, constrained by approved facts.
- Brainstorming: greater diversity may help.
- Calculations and business rules: do not use an LLM or temperature setting; use deterministic code.

---

## 1.6 Prompting as programming

### JTBD

Convert a product requirement into a repeatable model-call contract.

A prompt is a **soft program** because it instructs a probabilistic model. It is not deterministic enforcement.

### Production prompt contract

1. **Job:** one clear outcome.
2. **Context and definitions:** explain domain terms and boundaries.
3. **Variable input:** provide only the case-specific information required.
4. **Rules:** state critical behavioural constraints.
5. **Output contract:** define what the response must contain.
6. **Failure behaviour:** define `not_found`, ambiguity, refusal, or escalation behaviour.
7. **Examples when justified:** show difficult patterns that words alone do not capture.

### Stable versus variable

```text
Stable:
job + definitions + rules + output + failure behaviour

Variable:
the current customer's document or validated case data
```

### Few-shot prompting

Examples change the model's current context and token probabilities; they do not modify the model's weights and are not training.

Use examples when they improve a measured failure mode. Remove or change them when they introduce bias, overfitting, or unwanted copying.

### Prompt-improvement loop

```text
representative eval baseline
→ identify a measured failure
→ change one prompt component
→ rerun the same cases
→ compare target and regression metrics
→ version/promote or reject/rollback
```

Stop editing the prompt when the requirement is deterministic, legally mandatory, security-critical, or mathematically exact. Put that requirement in code, schema validation, permissions, or a human gate.

---

## Complete mini-build architecture

```text
prompt definition on SSD
+ synthetic statement on SSD
+ API key in ignored `.env`
→ Python process loads required values into RAM
→ OpenAI SDK builds an HTTPS request
→ API gateway authenticates the key
→ GPT-5.6 Luna interprets the statement
→ response returns to Python RAM
→ terminal displays the result
→ process ends and temporary RAM is released
```

### Component JTBD

| Component | JTBD |
|---|---|
| SSD/storage | Persist code, prompt, configuration, and documents across runs |
| Operating system/filesystem | Locate files, enforce permissions, and create the Python process |
| RAM | Provide fast temporary workspace for the running process |
| Python variable | Give a temporary runtime value a reusable name |
| Python program | Coordinate reading, request construction, API execution, response handling, and display |
| OpenAI SDK | Convert Python values into API requests and responses |
| API gateway | Authenticate and transport the request/response |
| LLM | Probabilistically interpret the document and generate requested fields |
| Terminal | Display output and errors for development and debugging |

The whole project is not loaded into RAM. The process loads the interpreter, referenced modules, executable representation of the script, prompt/constants, and runtime values created as needed. Unused documents and folders are not sent to the model.

---

## Exact model-visible content

The model receives:

```text
stable extraction instructions
+
<document>
complete selected statement text
</document>
```

The request also carries non-text controls such as model selection, reasoning effort, output-token limit, and storage preference.

The API key is used by the gateway for authentication; it is not included in the model-visible prompt.

---

## Text files, PDFs, OCR, and vision

| Input | Correct responsibility chain |
|---|---|
| Plain text | Python reads text → LLM interprets fields |
| Digital PDF with text layer | PDF parser or model file-input processing extracts text → LLM interprets |
| Scanned PDF | OCR/vision interprets pixels → LLM identifies business fields |

OCR answers: “What characters are visible?”
LLM extraction answers: “Which visible values represent lender, rate, or another business field?”

OpenAI can process PDFs using extracted text plus page images with a vision-capable model. A dedicated OCR/document service may be preferable when confidence scores, page coordinates, auditability, cost, or vendor control require it.

---

## What the Pillar 1 mini-build proves—and does not prove

### Proves

- Local secret loading works.
- The synthetic document is read successfully.
- The OpenAI request/response path works.
- The model returned the two expected fields for one clean case.

### Does not prove

- The output format will always be followed.
- Extracted values are always supported by evidence.
- Missing fields will never be hallucinated.
- Noisy or different documents will work.
- The system is production-ready.

Required reliability chain:

```text
LLM output
→ schema/structural validation
→ evidence validation
→ accept, bounded retry, or human review
```

Runtime validation protects one live result. Regression evals measure behaviour across representative cases; evals do not repair a live extraction.

These gaps lead directly to Pillar 2: Structured Output.

---

## High-value corrections to remember

| Incorrect statement | Correct statement |
|---|---|
| The model retrieves the answer from memory | It generates tokens using weights and current context |
| One weight stores one pattern | Patterns are distributed across many weights |
| The model remembers earlier calls | The application stores and resends required information |
| More context is always better | Context must be complete but relevant and focused |
| Temperature adds a fixed amount of randomness | It reshapes the probability distribution |
| Temperature zero guarantees correctness | It can repeatedly select a top-ranked wrong token |
| Prompt roles enforce security | They influence behaviour; external controls enforce security |
| Asking for JSON guarantees JSON | It is a soft request until schema-constrained and validated |
| Few-shot examples train the model | They affect only the current context and probabilities |
| Evals fix a bad live output | Runtime controls handle live failures; evals measure a dataset |

---

## Ten active-recall questions

1. What does an LLM do at each generation step?
2. Why can grounded extraction still hallucinate?
3. Where does an extracted value live after a model call ends?
4. What is the context window's JTBD, and why can excessive context reduce quality?
5. What belongs in stable instructions versus variable input?
6. Why are roles and document tags not security boundaries?
7. What different jobs do temperature and sampling perform?
8. Why can temperature zero produce a stable hallucination?
9. What are the seven blocks of a production prompt contract?
10. What does the current mini-build prove, and which reliability controls are still missing?

## Revision schedule

- **Day 1:** Explain the 80/20 summary and questions 1–4 without reading.
- **Day 3:** Draw the complete mini-build architecture and answer questions 5–8.
- **Day 7:** Answer questions 9–10 and explain the production failure chain using a missing-rate example.
