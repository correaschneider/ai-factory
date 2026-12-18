# Concepts

The factory is small on purpose: a handful of commands, a few agents and a contract. What makes it serve
different projects are four ideas.

## 1. One config per project

All project-specific knowledge lives in **`docs/factory.config.md`**, in the repository itself:
which tracker, which statuses, where the backend and frontend are, what the stack is, how to build, how to run the tests,
which branch to start from, how to commit.

The commands never have hardcoded values. They read `{config.git.base_branch}`, `{config.stack.backend.build}` and
so on. This has two consequences:

- **Every command starts with STEP 0:** it loads the config and validates the keys that factory needs. If
  one is missing, or if one is set to `TBD`, it **stops** and tells you which key to fill in, instead of
  improvising.
- **Switching projects does not change the factory.** Switching tracker, base branch or stack means editing the config.

See every key in the [Configuration reference](reference/config.md).

## 2. The contract and the drivers

The commands don't know whether the task is in Jira, ClickUp, GitLab, GitHub or a Markdown file. They talk
to the tracker only through **abstract operations** defined in `CONTRACT.md`:

| Operation | What it does |
|---|---|
| `fetch(id)` | reads the task: title, type, status, parent, branch, description |
| `transition(id, status)` | moves the task to a logical status |
| `comment(id, text)` | comments on the task |
| `create_child_bug(task, title, body)` | opens a bug linked to the task |
| `label(id, label)` | applies a logical label |
| `create_epic` · `create_story` · `link_dependency` · `update_epic` | authoring, used by the PO factory |

What translates each operation into the real call is the **driver** chosen in `tracker.driver`. There are two axes
of drivers for external systems, because the task and the code don't always live in the same system (task
in ClickUp, MR in GitLab, for example). A third axis, **E2E**, picks the frontend test tool used by the QA
factory (Cypress or Playwright):

```mermaid
flowchart LR
    C[Factory commands] -->|fetch, transition, comment…| T{{tracker.driver}}
    C -->|find_mrs, mr_diff, mr_comment| S{{scm.driver}}
    T --> J[jira]
    T --> K[clickup]
    T --> GI[github]
    T --> G[gitlab]
    T --> M[markdown]
    S --> GL[gitlab · glab]
    S --> GH[github · gh]
    C -->|E1–E7| E{{stack.frontend.e2e}}
    E --> CY[cypress]
    E --> PW[playwright]
```

**Golden rule:** if you need to edit a command to support a new tracker, something is wrong.
A new tracker is a new file in `drivers/trackers/`, and nothing else. See [Drivers](reference/drivers.md).

## 3. Logical statuses and labels

Each tracker names its states its own way. The factory uses **logical names**, and the config translates them to what
your tracker understands:

| Logical | Meaning | Used by |
|---|---|---|
| `backlog` | the story exists, nobody has started | PO creates here · DEV reads |
| `in_progress` | development in progress | DEV |
| `qa_gate` | ready for QA (handoff to QA) | DEV or CR moves · QA reads |
| `in_qa` | QA in progress | QA |
| `done` | approved in QA | QA |
| `review_gate` · `in_review` | ready for CR · CR in progress | CR |
| `review_approved` · `review_returned` | CR approved (moves forward) · CR rejected (goes back) | CR |
| `ready_to_deploy` · `deployed` | waiting for DevOps · deployed to the final environment (only with DevOps on) | QA or CR move · DevOps |

The value of each one depends on the driver: in Jira and ClickUp it is the status name (`"Em QA"`); in GitLab and GitHub it is
a state plus a label (`{state: opened, label: ready-for-qa}`); in Markdown it is a folder plus a label.

!!! warning "Gates must be distinguishable"
    `qa_gate` and `in_qa` can **never** resolve to the same value, nor can `review_gate` and `in_review`. This is how
    the factory knows a task is already being worked on and doesn't pick it up again.

## 4. Orchestrator, workers and gates

Each factory has an **orchestrator** (the command) and several **workers** (the roles). The orchestrator is the only one
that talks to you and to the tracker. The workers:

- each run in their **own context**, without inheriting the conversation;
- receive only a **briefing** (task, paths, scope) and return an artifact in `docs/initiatives/<name>/`;
- in the DEV factory they are *agents* with tools restricted by construction: the tech lead has neither `Edit` nor
  `Bash` (it cannot write code) and the code reviewer has no `Edit` (it doesn't fix what it reviews).

After each step there is a **gate**: the orchestrator checks that the expected artifact exists and has what it
needs. A failed gate stops the factory and reports; nothing is skipped or made up.

In the DEV factory the agents return a standardized `STATUS:`:

| STATUS | The orchestrator |
|---|---|
| `OK` · `PASSED` · `APPROVED` | continues |
| `APPROVED_WITH_NOTES` | continues and carries the caveats into the report |
| `REJECTED` · `FAILED` | goes back to the developer with the report, spending one attempt |
| `BLOCKED` | **stops and asks you** |
| `UPSTREAM_BUG` | escalates to you, without spending an attempt |

## 5. Artifacts: everything stays in the repository

Each initiative gets a `docs/initiatives/<name>/` folder with everything the factories produced:

```text
docs/initiatives/login-with-google/
├── discovery.md             # Discovery: pain, success, scope, access checklist
├── triage.md                # PO: existing work, blockers, chosen depth
├── brief.md                 # PO: lean depth only (replaces the three below)
├── research.md              # PO: market research (deep only)
├── codemap.md               # PO: what already exists in the code
├── blueprint.md             # PO: machine-ready specification
├── ux.md · ui.md            # UX/UI: flows, states, wireframe board · visual spec
├── architecture.md          # Architect: design, decisions, infra impact (ADRs in docs/adr/)
├── tasks-report.md          # PO: Epic and Stories created
├── tech-lead-APP-012.md     # DEV: technical plan
├── code-review-APP-012-1.md # DEV: review of attempt 1
├── self-test-APP-012.md     # DEV: build and manual checklist
├── doc-sync-report-APP-012.md
├── qa-plan-APP-012.md       # QA: test plan
├── qa-report-APP-012.md     # QA: result
├── evidence/                # QA: videos, screenshots, logs
└── ops-APP-020.md           # DevOps: pipeline/infra change
```

This gives traceability: you can find out why a decision was made by reading the blueprint and the technical plan,
months later.

## 6. The team: roles you turn on and off

The `team` block of the config says which roles the project has: Discovery, PO, UX/UI, Architect, tech lead,
developers, code review, QA, CR and DevOps. Without it, Discovery is on and the rest runs as before (UX/UI,
Architect and DevOps off).

- Every point that calls a role checks first that it is on. A role that is off is **skipped and named** in the
  final report; its own command stops and says which key turns it on.
- The task moves to the **next role that is on**: DEV → CR → QA → DevOps → `done`. With the PO off, tasks are
  created by hand and go straight to `/factory:dev`.

With everything on, the full flow is:

```mermaid
flowchart LR
    DI[Discovery] --> PO[PO triage] --> CM[Code map] --> UX[UX/UI] --> AR[Architect] --> BP[Blueprint] --> T[Stories]
    T --> DEV[DEV] --> CR[CR] --> QA[QA] --> OPS[DevOps deploy]
```

See [`/factory:discover`](factories/discover.md), [`/factory:ux`](factories/ux.md), [`/factory:arch`](factories/arch.md), [`/factory:ops`](factories/ops.md)
and the [`team` keys](reference/config.md).
