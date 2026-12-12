# Interview Notes: AI Agent Infrastructure (memory bank, AGENTS.md, rules, skills)

> Every snippet is from my project (HealthCore AI-driven Engineering: setting up a monorepo so AI coding agents can work safely in it, for a 12-clinic US/UK outpatient healthcare company).
> For each concept: what it is, the project snippet, and a likely interview question.

## Contents

- [Memory bank](#memory-bank)
  1. What a memory bank is, and why agents need persistent context
  2. Business context vs technical context
  3. Keeping the memory bank current
- [Agent protocol](#agent-protocol)
  4. `AGENTS.md`: session reads, pre-commit workflow, protected paths
  8. Guardrails: "do not touch" lists and "stop and ask"
- [Rules](#rules)
  5. Rules vs skills
  6. Rule scopes: always active, file-pattern, agent-requested
  9. Monorepo structure: one responsibility per folder, no parallel trees
  10. AI and regulated data: HIPAA, UK GDPR, no PHI in the repo
- [Skills](#skills)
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

---

## Agent protocol

### 4. `AGENTS.md`: session reads, pre-commit workflow, protected paths

`AGENTS.md` is a file at the repo root that tells **any** AI coding agent (Claude Code, Cursor, Windsurf, …) how to work in this repo. It's the team agreement for agents. It answers three questions:

1. **What do I read first?** (session start)
2. **What must I do before every commit?** (pre-commit workflow)
3. **What must I never touch without asking?** (protected paths)

Session start lists the files by path, in order:

```md
<!-- AGENTS.md -->
1. `BRIEFING.md`: the company briefing (source of truth for business facts)
2. `memory-bank/projectbrief.md`: business context (problems, KPIs, constraints)
3. `memory-bank/techContext.md`: technical context (stack, folder map, decisions)
4. `memory-bank/progress.md`: current state, open questions
5. The `README.md` of **every folder you are about to edit**
6. Every rule in `.agents/rules/` whose scope matches the task

Then, before the first edit, state in one or two sentences: the task, and the files or folders you plan to change.
```

The pre-commit workflow is a numbered list of verbs, each with a real command:

```md
<!-- AGENTS.md -->
1. **Confirm** you are on the task's feature branch, not `main`: `git branch --show-current`
2. **Run** the configured formatter, linter, type checker, and tests for every app you changed.
   *Today none are configured. If none exist, write "no checks configured" in the commit message. Never invent a command.*
3. **Review** the scope of the change with `git status` and `git diff --stat` ... Stage files **by name**, never with `git add .`.
4. **Verify** that no protected path appears in `git diff --cached --name-only` ...
5. **Scan** the added lines for secrets and real patient data (PHI) ...
6. **Update** `memory-bank/progress.md` if behaviour, structure, or decisions changed ...
7. **Stop** if any step above failed: do not commit. Report which step failed and why to the developer.
```

The secrets/PHI scan in step 5 had to be tuned. My first version matched plain words like "secrets", so it would have raised a false alarm on every commit (including on `AGENTS.md` itself). The final version only matches **added lines** that contain real values:

```bash
git diff --cached | grep -iE '^\+.*((password|passwd|api[_-]?key|secret|token)[[:space:]]*[:=]|[0-9]{3}-[0-9]{2}-[0-9]{4}|(date of birth|dob|nhs number|mrn)[[:space:]]*[:=])'
```

I tested it both ways: no matches on the real changes, and 4/4 matches on a fake diff with `api_key = …`, `password: …`, an SSN-format number, and a date of birth.

**Interview Q:** *What would you put in an `AGENTS.md` for a new repo?*

Three things. Which context files to read first, listed by path. An ordered pre-commit checklist where every step is a verb with a command, so it can be checked. And a list of protected paths that need human approval. Then keep it honest: only reference tools that actually exist. If there are no tests yet, say so instead of writing "run the tests".

**Interview Q:** *Why write "Never invent a command" in the workflow?*

Because agents fill gaps with plausible guesses. If the workflow says "run `npm test`" and there's no `package.json`, the agent either fails or makes something up. Saying "today none are configured, write 'no checks configured'" keeps the workflow true for the repo as it is now, and it's easy to update when tests are added.

**Interview Q:** *Why is `git add .` risky for an agent?*

It stages every changed file in the folder, so a stray `.env` with an API key, test data with real patient details, or `.DS_Store` junk can end up in a public repo. Staging files by name means only the files the task changed get committed.

### 8. Guardrails: "do not touch" lists and "stop and ask"

**Guardrails** are the limits on what an agent may do on its own. They are two lists:

- **Protected paths**: files the agent must not change without explicit human confirmation. Each one has a reason.
- **Stop-and-ask triggers**: situations where the agent must pause and ask instead of deciding alone.

```md
<!-- AGENTS.md -->
| Path              | Why it is protected |
| `BRIEFING.md`     | Source of truth for company context; copied verbatim from 4Geeks |
| `.devcontainer/`  | Shared development environment |
| `AGENTS.md`, `.agents/` | This protocol and its rules; changes need human approval |
| Lockfiles and CI config, once they exist | Generated files and shared pipelines |

Never delete files without confirmation, wherever they are.
```

```md
<!-- AGENTS.md -->
## 5. Stop and ask the developer when…
- The request is ambiguous, or could be read in more than one way.
- A fact you need is not in `BRIEFING.md` or the memory bank. Don't guess.
- The task would create a new top-level folder or a new app.
- The task touches patient data, or anything related to HIPAA or UK GDPR.
- The task requires changing a protected path.
- Any pre-commit step fails.

**Only commit or push when the developer asks you to.** Never open, merge, or close a Pull Request on your own.
```

**Interview Q:** *How do you stop an AI agent from making changes it shouldn't?*

Make the limits explicit and checkable. A protected-paths list (with a reason for each path) plus a pre-commit step that checks the staged files against that list. A list of stop-and-ask triggers, so the agent pauses on ambiguity, missing facts, or sensitive data instead of guessing. And keep irreversible or outward-facing actions (commit, push, merge, delete) with the human.

**Interview Q:** *Why should `AGENTS.md` protect itself?*

Otherwise an agent could "fix" its own rules to get past a check, for example by removing a protected path that's in its way. Changes to the protocol and rules are policy changes, so a human approves them.

**Interview Q:** *Isn't asking the human all the time slow?*

Only if the triggers are vague. These are specific and rare: ambiguity, a missing fact, a new top-level folder, patient data, a protected file, or a failed check. Everything else the agent does on its own. One question is much cheaper than undoing a wrong change in a regulated healthcare codebase.

---

## Rules

### 5. Rules vs skills

- A **rule** is a convention the agent must respect **while** it works. It describes how things must be. Example: "new frontends go in `uis/`".
- A **skill** is a procedure the agent **runs** to complete one task. It has inputs, steps, and an output. Example: "check my staged changes and report pass/fail".

```md
.agents/
├── rules/
│   └── monorepo-structure.md            # always true: where new code goes
└── skills/
    └── pre-commit-delivery-check/
        └── SKILL.md                     # run on demand: check staged changes
```

**Interview Q:** *What's the difference between a rule and a skill?*

A rule is a constraint, and a skill is a procedure. A rule shapes all matching work and has a scope. A skill is run for one task and has inputs, steps, and acceptance criteria. Quick test: if it says "always" or "never", it's a rule. If it says "do this, then this, then report", it's a skill.

**Interview Q:** *Why not put everything in `AGENTS.md`?*

The agent reads `AGENTS.md` every session, so a huge file wastes context and hides the important parts. I keep the protocol there and link to detailed rules and skills, which the agent opens when they apply.

### 6. Rule scopes: always active, file-pattern, agent-requested

A rule's **scope** says when it applies:

| Scope | Applies | Example |
|---|---|---|
| **Always active** | To every task | Where new code goes |
| **File-pattern** | Only when matching files are touched | Privacy rules for `data/**` |
| **Agent-requested** | When the agent decides it's relevant, based on the rule's description | How to write a database migration |

My rule states its scope on the first line:

```md
<!-- .agents/rules/monorepo-structure.md -->
**Scope: always active.** Apply this rule to every task in this repository, whatever files it touches.
```

(The other two examples in the table are illustrations. This project has one rule, and it's always active.)

**Interview Q:** *How do you choose a rule's scope?*

Ask when breaking the rule would hurt. Code can be put in the wrong folder during any task, so that rule is always active. A rule that only matters for certain files should use a file pattern. Keep "always active" rare, because those rules use context on every task.

### 9. Monorepo structure: one responsibility per folder, no parallel trees

A **monorepo** holds many projects in one repository. It stays navigable when each top-level folder has **one responsibility**. A **parallel tree** is a second place for the same thing, such as `/frontend` next to `uis/`.

```md
<!-- .agents/rules/monorepo-structure.md -->
| has screens or buttons, and is internal (dashboards, HR portal; entry view on `/`) | `uis/backoffice/` |
| exposes an API or runs on a server / queue | `services/`, inside the single centralized FastAPI app (decision D4) |

If nothing in the table fits, **stop and ask** the developer. Do not invent a new location.
```

A command makes the rule checkable. It prints staged new top-level entries that don't exist on `main`:

```bash
comm -13 <(git ls-tree --name-only main | sort) <(git diff --cached --name-only --diff-filter=A | cut -d/ -f1 | sort -u)
```

**Interview Q:** *Why do AI agents create duplicate folders, and how do you prevent it?*

An agent often falls back on common names like `/frontend` or `/api` when it doesn't know the repo's own layout. I prevent it with a folder table, an explicit "never create these" list, and a command that shows any new top-level folder.

**Interview Q:** *What are the trade-offs of a monorepo?*

Shared types, one set of rules, and changes across apps in a single PR are the benefits. An agent can also see the whole system. The costs are slower CI if you build everything on each change, and less isolation between teams. Clear folder ownership matters more as it grows.

### 10. AI and regulated data: HIPAA, UK GDPR, no PHI in the repo

- **PHI** (protected health information): health data that can be linked to a person.
- **HIPAA**: the US law that protects PHI. **UK GDPR**: the UK law for personal data, where health data gets extra protection.

HealthCore has clinics in both countries, so both apply. The project decision is simple: no real patient data in the repo.

```md
<!-- memory-bank/techContext.md -->
| D5 | No real patient data (PHI) and no secrets in the repo; use synthetic or anonymized data only | HIPAA + UK GDPR ... |
```

The pre-commit workflow supports that decision with a scan of the added lines (the full command is in concept 4), and any task that touches patient data is a "stop and ask" trigger.

**Interview Q:** *How do you use AI coding agents safely in a healthcare project?*

Keep real patient data away from the agent: use synthetic data in the repo and in tests. Write the constraint into the files the agent reads every session. Scan changes before each commit, and make anything touching patient data a human decision. Which AI tools may process PHI at all is a question for the compliance team.

**Interview Q:** *Is a pattern scan enough to protect patient data?*

No. It catches obvious cases such as `api_key = …`, SSN-format numbers, or a `date of birth:` field. It misses a patient's name in free text. It's one layer, together with synthetic data, human review, and access control. Git history also keeps deleted data, so preventing the commit is much easier than cleaning up later.

---

## Skills

### 7. Designing a skill: one objective, inputs, verifiable acceptance criteria

A good skill has four parts: **one objective**, **documented inputs**, **ordered steps**, and **acceptance criteria** anyone can check with a yes or no.

```md
<!-- .agents/skills/pre-commit-delivery-check/SKILL.md -->
## Objective
Verify that the currently staged changes pass every step of the `AGENTS.md` §3 pre-commit
workflow, and report a pass/fail result for each step.

## Inputs
| I1 | **Expected branch**: the task's feature branch | `feature/agent-memory-bank` |
| I2 | **Intended files**: the exact list of files this commit should contain | ... |

## Acceptance criteria
- [ ] **AC1, branch:** the output of step 1 equals I1, and is not `main`.
- [ ] **AC3, scope:** the staged file list from step 3 is **exactly** the I2 list, with no extra and no missing files.
- [ ] **AC5, secrets / PHI:** the step 5 command prints **nothing**.
```

It also says what it does **not** do:

```md
<!-- .agents/skills/pre-commit-delivery-check/SKILL.md -->
- This skill **checks**. It does not commit, push, stage, unstage, or fix anything.
```

I ran it on a real commit (the one that added the skill): all six criteria gave a clear answer, and the verdict was `READY TO COMMIT`.

**Interview Q:** *What makes acceptance criteria verifiable?*

Two people running the check get the same answer. "The code is clean" is an opinion. "The scan prints nothing" or "the staged files equal this list" is a fact you can show with a command.

**Interview Q:** *Why should a skill have only one objective?*

It's easier to test, reuse, and trust. If a skill checks, fixes, and commits, a failure could come from any part, and it could change things you didn't expect. Mine only checks and reports, so it's safe to run at any time.

**Interview Q:** *How do you test a skill?*

Run it on a real case and confirm every criterion gets a clear pass or fail. Then run it on a case that should fail, such as the wrong branch or an extra staged file. I ran the full skill on a passing case, and tested its two pattern checks (protected paths and the secrets scan) on inputs that should and shouldn't match. A full run on a bad commit is the next test I'd add.
