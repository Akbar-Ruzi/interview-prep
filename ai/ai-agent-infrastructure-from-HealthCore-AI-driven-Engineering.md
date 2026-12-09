# Interview Notes: AI Agent Infrastructure (memory bank, AGENTS.md, rules, skills)

> Every snippet is from my project (HealthCore AI-driven Engineering: setting up a monorepo so AI coding agents can work safely in it, for a 12-clinic US/UK outpatient healthcare company).
> For each concept: what it is, the project snippet, and a likely interview question.

## Contents

- [Memory bank](#memory-bank)
  1. What a memory bank is, and why agents need persistent context
  2. Business context vs technical context
  3. Keeping the memory bank current
- Agent protocol *(coming after `AGENTS.md`)*
  4. `AGENTS.md`: session reads, pre-commit workflow, protected paths
  8. Guardrails: "do not touch" lists and "stop and ask"
- Rules *(coming after `.agents/rules/`)*
  5. Rules vs skills
  6. Rule scopes: always active, file-pattern, agent-requested
  9. Monorepo structure: one responsibility per folder, no parallel trees
  10. AI and regulated data: HIPAA, UK GDPR, no PHI in the repo
- Skills *(coming after `.agents/skills/`)*
  7. Designing a skill: one objective, inputs, verifiable acceptance criteria

---

## Memory bank

### 1. What a memory bank is, and why agents need persistent context

A **memory bank** is a small set of Markdown files that an AI coding agent reads at the start of **every** session. An agent has no memory between sessions; the memory bank is its memory. It is not static documentation: it's the **active context** (what the company is, how the repo works, what's done, what's next), and it must be kept up to date.

My memory bank has three files, each with one job:

```md
memory-bank/
├── projectbrief.md   # business context: company, problems, KPIs, constraints
├── techContext.md    # technical context: stack, folders, decisions, constraints
└── progress.md       # current state: done, in progress, next, open questions
```

Each file says what it is and where the truth lives:

```md
<!-- memory-bank/projectbrief.md -->
> **Memory bank: business context.** Read this at the start of every session (see `AGENTS.md`).
> **Source of truth:** [`BRIEFING.md`](../BRIEFING.md). Every fact and number here comes from it.
> If they disagree, `BRIEFING.md` wins: fix this file, never the briefing.
```

**Interview Q:** *Why does an AI coding agent need a memory bank? Isn't the code enough?*

The code shows *what* exists, not *why*. It doesn't say that patient data falls under HIPAA and UK GDPR, which folder a new app belongs in, or which decisions are still open. Without that context, every session starts from zero: the agent guesses, invents structure, and repeats the same mistakes. A memory bank gives it the same starting knowledge a new team member would get on day one.

**Interview Q:** *How is a memory bank different from normal documentation?*

Documentation is written for humans and often goes stale. A memory bank is written so an agent can **act on it without guessing**: short, specific, and read every session. It's part of the workflow (the agent must read it before editing and update it before committing), so a stale memory bank is treated as a bug.

### 2. Business context vs technical context

- **Business context** (`projectbrief.md`): who the company is, the problems, the KPIs, the constraints. It answers *why* we build something.
- **Technical context** (`techContext.md`): stack, folder map, decisions taken, technical constraints. It answers *how* and *where*.

Keeping them separate keeps each file focused. The value comes from **cross-referencing** them, so a business KPI ties to a concrete place in the code:

```md
<!-- memory-bank/techContext.md -->
| Need (owner, from `projectbrief.md`)                                          | Intended location |
| No-show prediction model (22% no-show KPI), claims denial risk (14% denial KPI) | Data and evaluation in `data/`; **where the model is served is not decided** |
| Appointment reminders, Monday 7am weekly report, threshold alerts, denied-claim follow-ups | `workflows/` |
| Dashboards: clinical ops, patient experience, billing, compliance, HR KPI, executive | `uis/backoffice` |
```

When something isn't decided, the file says so explicitly instead of leaving a gap:

```md
<!-- memory-bank/techContext.md -->
> Anything not yet decided is marked **Not decided**. Do not fill those gaps by guessing: ask the developer.

| Frontend framework | **Not decided** |
| Database           | **Not decided** |
```

**Interview Q:** *Why include business context at all? The agent only writes code.*

Because the right code depends on the business. Knowing that patient data is regulated changes how you log, store, and test. Knowing that the 22% no-show rate is the key KPI tells you what a feature must improve. An agent with only technical context can write correct code that solves the wrong problem.

**Interview Q:** *How do you stop an agent from hallucinating facts about the project?*

Give it one source of truth (`BRIEFING.md`), require every number in the memory bank to trace back to it, and mark unknowns explicitly as **"Not decided"** with an instruction to ask. Agents fill silence with plausible guesses. An explicit "not decided, ask" removes the silence.

### 3. Keeping the memory bank current

A memory bank that isn't updated becomes **wrong context**, which is worse than none because the agent trusts it. So `progress.md` is a **living log**, not a roadmap, and updating it is a step in the pre-commit workflow.

```md
<!-- memory-bank/progress.md -->
> This is a **living log**, not a roadmap. Update it whenever behaviour, structure, or
> decisions change (this is part of the pre-commit workflow in `AGENTS.md`).
```

Open questions have a clear path to becoming decisions:

```md
<!-- memory-bank/progress.md -->
| Q2 | The name of the FastAPI app subfolder inside `services/` (e.g. `api/`) | Backend milestone |
| Q3 | Frontend framework for `uis/`                                     | Web milestone     |

When a question is answered, record the decision in `techContext.md` §5 and remove it here.
```

A dated change log shows what changed and when:

```md
<!-- memory-bank/progress.md -->
| Date       | Change |
| 2026-12-09 | Added `memory-bank/progress.md` |
| 2026-12-08 | Added `memory-bank/projectbrief.md` and `memory-bank/techContext.md` |
```

**Interview Q:** *How do you keep a memory bank from going stale?*

Make updating it part of the process, not a good intention: the pre-commit workflow says "update `progress.md` if behaviour, structure, or decisions changed". Keep each fact in one place (decisions in `techContext.md`, status in `progress.md`) so there's only one spot to update. Cross-check against the source of truth: in this project, a script confirmed every number in the memory bank appears in `BRIEFING.md`, and it caught a wrong date I had written in the change log.

**Interview Q:** *What's the difference between `progress.md` and a roadmap?*

A roadmap is a plan of what you *hope* to build. `progress.md` records what is **actually true today**: what's implemented, what's in progress, and what's still undecided. An agent needs facts about the current state, not aspirations; otherwise it assumes features exist that were only planned.
