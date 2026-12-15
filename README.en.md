# JawneX AI Coding Playbook

**Business-driven Human × AI Engineering Methodology**

> AI Coding is not "let the AI write code" — it is humans and AI delivering reliable software under explicit business goals, engineering standards, verification mechanisms and risk boundaries.

[中文](./README.md) | English

Status: **V1.0 Development Candidate** · License: CC BY 4.0 (content) + MIT (code examples)

**Author & Maintenance:** JawneX (project initiation, research direction, product definition, key decisions, final review) × AI Agent (asset audit, method distillation, architecture design, documentation, engineering work). Methods are **distilled from real engineering practice and organized with general software engineering principles** — see the Practice / Pattern / Framework distinction below.

---

## Why This Playbook Exists

As AI lowers the marginal cost of code generation, software engineering still has to handle business definition, context management, human review, quality verification, risk control and reliable delivery:

1. **Wrong direction** — with vague requirements, AI confidently invents features; the faster it generates, the further it drifts
2. **Hallucination in business results** — LLMs making business decisions (matching, inventory, compliance) produce confident errors
3. **Status inflation** — "the AI said it's done" ≠ done; after sessions end, even you don't know where things stand
4. **Delivery gap** — "it runs on my machine" and "anyone can reproduce it from the docs" are separated by four pitfalls

The answers are not better prompts but **engineering mechanisms**: business definition before generation, standards constraining behavior, evidence judging status, layered authority controlling risk, reproducible delivery, and continuous knowledge accumulation.

**Method provenance terms** (used consistently across the repo):

| Type | Meaning | Example |
|---|---|---|
| **Practice** | Engineering behavior actually carried out | Constraining AI with AGENTS.md; pre-release secret scanning |
| **Pattern** | Engineering pattern induced from repeated practice | The 12-section task contract structure (induced after recurring across projects) |
| **Framework** | A framework formed by organizing engineering experience afterward | The full L1–L4 statement of the Four-Level Execution Authority model — the underlying practices are real (execute directly / confirm first / human-only / stop), but the complete framework is a later research synthesis, not a theory that existed when the practices happened |

## Six Engineering Principles

| # | Principle | In one sentence |
|---|---|---|
| P01 | **Build the Right Thing** | Freeze scope and acceptance criteria before generating any code |
| P02 | **Build It Right** | Constrain AI behavior with written standards (AGENTS, task contracts), not conversational tacit understanding |
| P03 | **Verify Everything** | Engineering status is decided by evidence, never by AI completion claims |
| P04 | **Control the Risk** | Authority levels, isolation and graceful stops are embedded in the whole process |
| P05 | **Deliver Reliably** | Delivery means "reproducible by others from public docs" |
| P06 | **Accumulate Knowledge** | The second time a pit appears, it must become a standard, template or skill |

P03 and P04 cut **across** the whole lifecycle — they are not late-stage checklists. Full principle cards: [principles/engineering-principles.md](./principles/engineering-principles.md)

## Five Core Models

| Model | Engineering problem it solves | Read |
|---|---|---|
| **Structured Task Contract** | Vague instructions, scope creep, unrecoverable interruptions (Lite/Standard/Advanced) | [models/structured-task-contract.md](./models/structured-task-contract.md) |
| **Three-Layer AI Responsibility** | LLM hallucination leaking into business results | [models/three-layer-ai-responsibility.md](./models/three-layer-ai-responsibility.md) |
| **Four-State Completion** | Implemented ≠ Tested ≠ Accepted ≠ Delivered | [models/four-state-completion.md](./models/four-state-completion.md) |
| **Four-Level Execution Authority** | AI overreach, irreversible mistakes, post-blockage chaos | [models/four-level-execution-authority.md](./models/four-level-execution-authority.md) |
| **Evidence-Driven Engineering** | AI reports treated as facts | [models/evidence-driven-engineering.md](./models/evidence-driven-engineering.md) |

## Engineering Toolkit

Five copy-and-fill templates — the working form of the models above — plus a lightweight **[Starter Kit](./starter-kit/)** (copy five files and you're started):

| Template | Question it answers | When to use | Template / Example |
|---|---|---|---|
| T01 Project Context | What is this project? | At project start; keep updated | [Template](./templates/project-context/template.md) / [Example](./templates/project-context/example.md) |
| T02 AGENTS | How should AI participate in this project? | At project start; update on rule changes | [Template](./templates/agents/template.md) / [Example](./templates/agents/example.md) |
| T03 Task Contract | What must this task accomplish? | **Before every task**, level by risk | [Lite](./templates/task-contract/lite.md) · [Standard](./templates/task-contract/standard.md) · [Advanced](./templates/task-contract/advanced.md) / [Example](./templates/task-contract/example.md) |
| T04 Acceptance Checklist | Does the task meet the agreed acceptance criteria? | After implementation, before acceptance | [Template](./templates/acceptance/template.md) / [Example](./templates/acceptance/example.md) |
| T05 Release Checklist | Is the project ready for delivery to the target environment? | Before release / post-release verification | [Template](./templates/release/template.md) / [Example](./templates/release/example.md) |

Information is filled once: project facts only in T01, behavior rules only in T02, acceptance criteria defined in T03 and imported into T04. Details: [templates/README.md](./templates/README.md).

## Engineering Lifecycle

Nine stages — Problem Discovery → Product Definition → Solution Design → Context Preparation → Task Planning → Implementation → Verification → Delivery → Retrospective — with three scenario adaptations (greenfield / incremental / maintenance) and eight cross-cutting mechanisms. See [methodology/engineering-lifecycle.md](./methodology/engineering-lifecycle.md).

## How to Use (Quick Start)

**Fastest path**: copy the five files of the [Starter Kit](./starter-kit/) into your project root (⚠️ do not copy its README — it would overwrite yours), then fill in the blanks.

Without the Starter Kit:

1. Read the [Structured Task Contract](./models/structured-task-contract.md); pick **Lite / Standard / Advanced** by task risk and fill in the [matching template](./templates/task-contract/lite.md)
2. Set up [Project Context](./templates/project-context/template.md) and [AGENTS rules](./templates/agents/template.md) for the project — one-time investment, long-term reuse
3. Confirm execution authority per the [Four-Level Execution Authority model](./models/four-level-execution-authority.md)
4. After execution, judge status with the [Acceptance Checklist](./templates/acceptance/template.md) — use evidence, not AI claims
5. Judge delivery with the [Release Checklist](./templates/release/template.md): others can reproduce it from public docs
6. The second time a pit appears, sediment it into a standard/template/skill (P06)

## Real-world Evidence

Methods here come from real projects. The first fully delivered case: **[HomeFlow AI](https://github.com/Jawnex/homeflow-ai)** (v0.1.0) — a business-driven AI sales agent with three-layer responsibility, output guardrails and standardized open-source delivery. Release: [v0.1.0](https://github.com/Jawnex/homeflow-ai/releases/tag/v0.1.0). Verification record (scoped precisely): 95 offline tests passed; anonymous clone reproduced in a fresh environment; public access checks at release time all passed.

**Honest limits (two levels):** at the *project* level, HomeFlow's delivery results are genuine, verifiable records. At the *method* level, HomeFlow's successful delivery **does not prove** the Playbook's overall effectiveness — there is no controlled experiment, and no efficiency percentages are claimed; the Playbook states what problems each method has solved. Other boundaries: distilled from personal and small-scale projects; large-team governance and multi-agent orchestration are not yet covered.

## Reading Paths

| Reader | Path |
|---|---|
| **AI Coding beginner** | Principles → [Starter Kit hands-on](./starter-kit/) → start with Lite contracts → lifecycle |
| **Software engineer** | Five models (jump by pain point) → [toolkit templates](./templates/README.md) → glossary |
| **PM / solution roles** | P01 → Three-Layer model → lifecycle → business-rule design in the [HomeFlow public repo](https://github.com/Jawnex/homeflow-ai) |
| **Hiring / tech evaluation** | Five models → lifecycle → Human × AI collaboration → [HomeFlow public repo](https://github.com/Jawnex/homeflow-ai) (with release verification record) |

## Human × AI Contribution & Review Status

- Human: project initiation, research direction, product definition, key decisions, final review
- AI Agent: asset audit, method distillation, architecture design, documentation, engineering work — all output passed human review and quality gates
- **Current review status**: the README and first-round core content were human-reviewed with fixes applied; the five templates and Starter Kit added in this round **await human review**; formal release has not started

## Project Status & Roadmap

- ✅ Done: six principle cards / five model articles / lifecycle / collaboration / content & evidence standard / glossary / **five engineering templates with examples / Starter Kit**
- 🔨 In progress: HomeFlow flagship case / first anti-pattern batch
- 📋 Planned: full ten-chapter main line / more cases / template expansion / English expansion
- Details: [ROADMAP.md](./ROADMAP.md)

## License

Dual licensing: methodology/standards/templates/case documents → **CC BY 4.0**; standalone code/script examples → **MIT**. Third-party content stays under its own license. See [LICENSE](./LICENSE).
