# JawneX AI Coding Playbook

**Business-driven Human × AI Engineering Methodology**

> AI Coding is not "let the AI write code" — it is humans and AI delivering reliable software under explicit business goals, engineering standards, verification mechanisms and risk boundaries.

[中文](./README.md) | English

Status: **V1.0 Development Candidate** · License: CC BY 4.0 (content) + MIT (code examples)

**Author & Maintenance:** JawneX (project initiation, research direction, product definition, key decisions, final review) × AI Agent (asset audit, method distillation, architecture design, documentation, engineering work). All methods come from real project practice; this repository is AI-coding-assisted and human-reviewed.

---

## Why This Playbook Exists

Once AI drove code-generation cost to near zero, the real bottlenecks moved:

1. **Wrong direction** — with vague requirements, AI confidently invents features; the faster it generates, the further it drifts
2. **Hallucination in business results** — LLMs making business decisions (matching, inventory, compliance) produce confident errors
3. **Status inflation** — "the AI said it's done" ≠ done; after sessions end, even you don't know where things stand
4. **Delivery gap** — "it runs on my machine" and "anyone can reproduce it from the docs" are separated by four pitfalls

The answers are not better prompts but **engineering mechanisms**: business definition before generation, standards constraining behavior, evidence judging status, layered authority controlling risk, reproducible delivery, and continuous knowledge accumulation. Every mechanism in this Playbook comes from real projects — each with its evidence and applicability boundaries stated.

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

## Engineering Lifecycle

Nine stages — Problem Discovery → Product Definition → Solution Design → Context Preparation → Task Planning → Implementation → Verification → Delivery → Retrospective — with three scenario adaptations (greenfield / incremental / maintenance) and eight cross-cutting mechanisms. See [methodology/engineering-lifecycle.md](./methodology/engineering-lifecycle.md).

## How to Use (Quick Start)

1. Read the [Structured Task Contract](./models/structured-task-contract.md); pick **Lite / Standard / Advanced** by task risk
2. Pin down goal, working boundary (writable / read-only / off-limits) and **acceptance criteria**
3. Confirm execution authority per the [Four-Level Execution Authority model](./models/four-level-execution-authority.md)
4. After execution, judge status with the [Four-State Completion model](./models/four-state-completion.md) — use evidence, not AI claims
5. Delivery = "others can reproduce it from public docs"
6. The second time a pit appears, sediment it into a standard/template/skill (P06)

> The five formal templates (Project Context / AGENTS / Task Contract / Acceptance / Release) are built in the next development phase — this release ships the models and usage.

## Real-world Evidence

Every method here comes from real projects. The first fully verified case: **[HomeFlow AI](https://github.com/Jawnex/homeflow-ai)** (v0.1.0) — a business-driven AI sales agent with three-layer responsibility, output guardrails, 95 offline tests and standardized open-source delivery. Release: [v0.1.0](https://github.com/Jawnex/homeflow-ai/releases/tag/v0.1.0). Delivery verification: anonymous clone, fresh virtualenv, **95 passed**; anonymous access checks all 200. The full flagship case narrative ships in a later release per the Roadmap.

**Honest limits:** methods are distilled from personal and small-scale projects; large-team governance and multi-agent orchestration are not yet covered; **there is no controlled experiment proving effectiveness** — this Playbook states what problems each method has solved, not efficiency percentages.

## Reading Paths

| Reader | Path |
|---|---|
| **AI Coding beginner** | Principles → Lifecycle → HomeFlow case (external) → start with Lite contracts |
| **Software engineer** | Five models (jump by pain point) → checklists → chapter details |
| **PM / solution roles** | P01 → Three-Layer model → lifecycle → business-rule design in cases |
| **Hiring / tech evaluation** | Five models → lifecycle → Human × AI collaboration → [HomeFlow public repo](https://github.com/Jawnex/homeflow-ai) → anti-patterns (later release) |

## Project Status & Roadmap

- ✅ Done: six principle cards / five model articles / lifecycle / collaboration / content & evidence standard / glossary
- 🔨 In progress: five P0 templates (next phase) / HomeFlow flagship case / first anti-pattern batch
- 📋 Planned: full ten-chapter main line / more cases / template expansion / English expansion
- Details: [ROADMAP.md](./ROADMAP.md)

## License

Dual licensing: methodology/standards/templates/case documents → **CC BY 4.0**; standalone code/script examples → **MIT**. Third-party content stays under its own license. See [LICENSE](./LICENSE).
