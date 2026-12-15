# JawneX AI Coding Playbook

**Business-driven Human × AI Engineering Methodology**

> AI Coding is not "let the AI write code" — it is humans and AI delivering reliable software under explicit business goals, engineering standards, verification mechanisms and risk boundaries.

[中文](./README.md) | English

Status: **[v1.0.0 released](https://github.com/Jawnex/ai-coding-playbook/releases/tag/v1.0.0)** (2026-12-16) · License: CC BY 4.0 (content) + MIT (code examples)

**Author & Maintenance:** JawneX (project initiation, research direction, product definition, key decisions, final review) × AI Agent (asset audit, method distillation, architecture design, documentation, engineering work). Methods are **distilled from real engineering practice and organized with general software engineering principles** — see the Practice / Pattern / Framework distinction below.

---

## Quick Start

**Fastest path**: copy the five template files of the [Starter Kit](./starter-kit/) into your project root (⚠️ copy the five template files only — do not copy its README, and check whether target files already exist), then fill in the blanks. Send the universal startup prompt inside the Starter Kit to your AI and begin.

Without the Starter Kit:

1. Read the [Structured Task Contract](./models/structured-task-contract.md); pick **Lite / Standard / Advanced** by task risk and fill in the [matching template](./templates/task-contract/lite.md)
2. Set up [Project Context](./templates/project-context/template.md) and [AGENTS rules](./templates/agents/template.md) for the project — one-time investment, long-term reuse
3. Confirm execution authority per the [Four-Level Execution Authority model](./models/four-level-execution-authority.md)
4. After execution, judge status with the [Acceptance Checklist](./templates/acceptance/template.md) — use evidence, not AI claims
5. Judge delivery with the [Release Checklist](./templates/release/template.md): others can reproduce it from public docs
6. The second time a pit appears, sediment it into a standard/template/skill (P06)

## Why This Playbook Exists

As AI lowers the marginal cost of code generation, software engineering still has to handle business definition, context management, human review, quality verification, risk control and reliable delivery:

1. **Wrong direction** — with vague requirements, AI confidently invents features; the faster it generates, the further it drifts
2. **Hallucination in business results** — LLMs making business decisions (matching, inventory, compliance) produce confident errors
3. **Status inflation** — "the AI said it's done" ≠ done; after sessions end, even you don't know where things stand
4. **Delivery gap** — "it runs on my machine" and "anyone can reproduce it from the docs" are separated by four pitfalls

The answers are not better prompts but **engineering mechanisms**.

**Method provenance terms** (used consistently across the repo):

| Type | Meaning | Example |
|---|---|---|
| **Practice** | Engineering behavior actually carried out | Constraining AI with AGENTS.md; pre-release secret scanning |
| **Pattern** | Engineering pattern induced from repeated practice | The 12-section task contract structure |
| **Framework** | A framework formed by organizing engineering experience afterward | The full L1–L4 statement of the Four-Level Execution Authority model — the underlying practices are real, but the complete framework is a later research synthesis, not a theory that existed when the practices happened |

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

Five copy-and-fill templates — the working form of the models. Information is filled once: project facts only in T01, behavior rules only in T02, acceptance criteria defined in T03 and imported into T04:

| Template | Question it answers | When to use | Template / Example |
|---|---|---|---|
| T01 Project Context | What is this project? | At project start; keep updated | [Template](./templates/project-context/template.md) / [Example](./templates/project-context/example.md) |
| T02 AGENTS | How should AI participate in this project? | At project start; update on rule changes | [Template](./templates/agents/template.md) / [Example](./templates/agents/example.md) |
| T03 Task Contract | What must this task accomplish? | **Before every task**, level by risk | [Lite](./templates/task-contract/lite.md) · [Standard](./templates/task-contract/standard.md) · [Advanced](./templates/task-contract/advanced.md) / [Example](./templates/task-contract/example.md) |
| T04 Acceptance Checklist | Does the task meet the agreed acceptance criteria? | After implementation, before acceptance | [Template](./templates/acceptance/template.md) / [Example](./templates/acceptance/example.md) |
| T05 Release Checklist | Is the project ready for delivery to the target environment? | Before release / post-release verification | [Template](./templates/release/template.md) / [Example](./templates/release/example.md) |

Details: [templates/README.md](./templates/README.md).

## Engineering Lifecycle

Nine stages — Problem Discovery → Product Definition → Solution Design → Context Preparation → Task Planning → Implementation → Verification → Delivery → Retrospective — with three scenario adaptations (greenfield / incremental / maintenance) and a minimal mandatory set for any task. See [methodology/engineering-lifecycle.md](./methodology/engineering-lifecycle.md).

## Case Study — HomeFlow AI

**[HomeFlow AI](https://github.com/Jawnex/homeflow-ai)** (v0.1.0) — the full path from a business problem to reliable AI Agent delivery: why all business adjudication goes to a deterministic rule engine, how the output guardrail intercepts hallucination, how an anonymous clone reproduces the project in a fresh environment (95 passed), and how multi-target delivery presents partial-delivery status honestly.

Case article (with method mapping and honest limits): [case-studies/homeflow-ai.md](./case-studies/homeflow-ai.md) · Release: [v0.1.0](https://github.com/Jawnex/homeflow-ai/releases/tag/v0.1.0)

## Anti-patterns

First batch of six (each backed by a real case or a clearly marked teaching example): blind template copying / premature completion / stale validation / uncontrolled LLM decisions / incomplete release checklist / unsafe recovery attempts.
See [anti-patterns/README.md](./anti-patterns/README.md).

## Reading Paths

| Reader | Path |
|---|---|
| **AI Coding beginner** | [Starter Kit hands-on](./starter-kit/) → start with Lite contracts → principles → lifecycle |
| **Software engineer** | Five models (jump by pain point) → [toolkit templates](./templates/README.md) → [anti-patterns](./anti-patterns/README.md) → glossary |
| **PM / solution roles** | P01 → Three-Layer model → lifecycle → business-rule design in the [flagship case](./case-studies/homeflow-ai.md) |
| **Hiring / tech evaluation** | Five models → [flagship case](./case-studies/homeflow-ai.md) → Human × AI collaboration → [HomeFlow public repo](https://github.com/Jawnex/homeflow-ai) (with release verification record) |

## Human × AI Contribution & Review Status

- Human: project initiation, research direction, product definition, key decisions, final review
- AI Agent: asset audit, method distillation, architecture design, documentation, engineering work — all output passed human review and quality gates
- **Review status**: the README and core content were human-reviewed across rounds; V1.0 was published on 2026-12-16 after final human confirmation — [Release v1.0.0](https://github.com/Jawnex/ai-coding-playbook/releases/tag/v1.0.0)

## Method Provenance & Limits

- Distilled from **personal and small-scale projects**; large-team governance and multi-agent orchestration are not yet covered
- **No controlled experiment on effectiveness** — this Playbook states what problems each method has solved, not efficiency percentages
- HomeFlow's delivery results (tests / reproduction / access checks) are verification records of **that project**, and do not prove the overall effectiveness of this Playbook
- Models and frameworks are practical syntheses and organizing structures, not original industry standards

## Project Status & Roadmap

- ✅ v1.0.0 released (2026-12-16): six principles / five models / lifecycle / collaboration / five templates with examples / Starter Kit / flagship case study / first anti-pattern batch
- 📋 Planned: full ten-chapter main line / auxiliary cases / self-referential case / English expansion — see [ROADMAP.md](./ROADMAP.md)

## License

Dual licensing: methodology/standards/templates/case documents → **CC BY 4.0**; standalone code/script examples → **MIT**. Third-party content stays under its own license. See [LICENSE](./LICENSE).
