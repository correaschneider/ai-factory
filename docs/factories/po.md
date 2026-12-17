# /factory:po

Turns a **roadmap initiative** into **Epic + Stories ready in the tracker**, with a specification
detailed enough for the DEV factory to implement without researching again.

```text
/factory:po <initiative> [--depth lean|standard|deep] [--model role=value]
```

Example: `/factory:po Payment gateway integration`. Without an argument, the factory asks which
initiative to process. Everything it produces goes into `docs/initiatives/<initiative-in-kebab-case>/`.

## Before the triage: Discovery

With Discovery on (the default), the PO first makes sure the initiative is understood: when the text does not state
the pain, the success signal and the scope, it [interviews you](discover.md) in short rounds and writes
`discovery.md`, with the keys and accounts the work will need. The triage, brief and blueprint read it.

## Depth: how much documentation the initiative deserves

Not every request deserves a market study. Before any agent runs, the orchestrator does a short **triage**:

1. **Looks for existing work** in the tracker (`search`), open and closed, so it never creates a duplicate.
2. **Re-checks stated blockers**: if an existing story says it is blocked by a folder that is not merged yet, it
   checks the base branch now and reports it when the blocker no longer holds.
3. **Suggests a depth** with two or three reasons, and you confirm (or pass `--depth` to choose yourself).

| Depth | When | What it produces |
|---|---|---|
| `lean` | removal, rename, config, text, maintenance SQL, bug with a known cause | one `brief.md` (~80 lines): the pain, **where to change with `file:line`**, acceptance criteria, risks, 1 to 3 Stories |
| `standard` | change inside an existing area, with a known solution | `codemap.md` + `blueprint.md`, short (~300 lines together), no market research |
| `deep` | new capability, open solution, market/UX references matter | the full pipeline below: research, code map, blueprint |

Money, auth, personal data, irreversible data changes and new integrations never go below `standard`. An open
business decision (a KPI formula, a process rule) does not raise the depth: it becomes a question with a
recommendation. The depth goes on every issue as the label `depth:<value>`, and the DEV factory inherits it.
A `lean` brief that finds the solution is not settled returns `ESCALATE` and the factory asks before going deeper.

In every depth, **1 Story = 1 reviewable PR**: a change is not split by layer, and the Epic's shared decisions
are written once, in the Epic, not copied into every Story. A `lean` initiative with a single Story has no Epic.

## Pipeline (`deep`)

The four steps run **in sequence**, each in an isolated agent, with a gate at the end:

```mermaid
flowchart LR
    R[1 · Researcher<br/>research.md] --> M[2 · Code Map<br/>codemap.md]
    M --> B[3 · Blueprint<br/>blueprint.md]
    B --> T[4 · Tasks<br/>Epic + Stories]
    T --> H([handoff to DEV])
```

Research and mapping could run in parallel, but the sequence is intentional: the code map is better
when it already knows what the market does.

### 1. Researcher: what the market does

Investigates how other products solve the problem. **Focus on product, never on architecture**.

- Reads the product context from the config: `product.domain`, `product.personas`, `product.competitors` and
  `product.compliance`.
- Searches the web for at least **three competitors**: the listed ones, or ones discovered from the domain.
- Gathers good practices, anti-patterns, benchmarks with real numbers and the concerns of each compliance
  regime (LGPD, for example).
- Separates **MVP (80/20)** from **full scope**.

**Gate:** `research.md` with a comparison table, an MVP recommendation and, if there is compliance, the check.
Couldn't find a benchmark? The report says it couldn't find one; the rule is not to make up data.

### 2. Code Map: what already exists

Cross-references the initiative with the project's **CodeBase** (`docs_map.codebase`), reading the **maps and the documentation
before opening source code**. If it needs to open a file, it records which one and why.

Delivers:

- what related things already exist (entities, services, jobs, pages, routes, with paths);
- **gap analysis** per feature: ✅ already exists · 🟡 partial · ❌ build from scratch · ⚠️ conflicts;
- dependencies, required migrations, affected areas, technical risks and suggested order.

**Gate:** mapped the existing code, the gaps, the dependencies and the risks.

### 3. Blueprint: the machine-ready specification

The blueprint **is not for a human to interpret**: it is for the tech lead to consume without ambiguity. For each
MVP feature:

| Section | Content |
|---|---|
| Current context | what exists in the code, with the real names from the code map |
| Backend | persistence (fields, types, indexes), services with signature and types, endpoints with route, validation and **authorization** |
| Frontend | route and guard, components, data service, types, menu per role |
| Error handling | HTTP status and error codes in the project's format |
| Acceptance criteria | **testable** checkboxes: happy path, validations, permissions per persona, edge cases |
| Compliance and observability | consent, retention, auditing, when the domain calls for it |

The vocabulary (migration, controller, entity, use case…) comes from `config.stack`, so the blueprint of
a Laravel project and that of a NestJS one each speak their own language. Whatever is unclear becomes a **question**, not
an assumption.

**Gate:** each feature has backend, frontend, error handling, testable criteria and complexity
(S/M/L).

### 4. Tasks: Epic and Stories in the tracker

Uses the contract's authoring operations, so it works the same in Jira, ClickUp, GitLab, GitHub or Markdown:

1. creates the **Epic** with a summary, the MVP scope and pointers to the three artifacts;
2. creates **one Story per MVP feature**, with the **full blueprint block in the body** (without
   summarizing: this is what DEV will read);
3. links the dependencies **in both directions** and checks there are no cycles;
4. updates the Epic with the Stories table;
5. writes `tasks-report.md` with the created IDs.

**Gate:** Epic and Stories created, linked and listed in the report.

## Optional roles inside the pipeline

| Step | Runs when | Output |
|---|---|---|
| [UX/UI](ux.md) | after the Code Map, `team.ux_ui.enabled`, depth ≥ `from_depth` (never `lean`), and the triage marks UI impact | `ux.md` (+ `ui.md`), wireframe board |
| [Architect](arch.md) | before the Blueprint, `team.architect.enabled`, depth ≥ `from_depth` **or** an architecture signal in the triage | `architecture.md`, ADRs; waits for your OK when `approval: human` |
| Wireframes by the PO | UX/UI off, `standard`/`deep`, UI impact | a "Wireframes" section in the blueprint and a board |

The triage now also reports **UI impact** (`none`, `flow`, `visual`) and an **architecture signal**. Each step checks
that its role is on; a role that is off is skipped and named in the report. Infra needs listed by the Architect are
**proposed** as Stories labeled `ops`, and created only after you confirm.

## What the PO factory doesn't do

- **It doesn't prioritize the sprint.** The stories are born in the backlog; order is the team's decision.
- **It doesn't create stories for Phase 2.** The full scope is described in the Epic, only as a reference.
- **It doesn't decide internal architecture.** Layers, patterns and code split belong to the tech lead, in DEV; system
  design belongs to the Architect, when that role is on.

## Config it requires

`product.domain`, `product.personas`, `docs_map.codebase`, `stack.backend`, `stack.frontend` and the driver's
authoring keys (`tracker.project_path` in GitLab; `board_path`, `epic_folder`, `story_folder` and
`issue.id_format` in Markdown).

## Default models

| Role | Model |
|---|---|
| `po.researcher` · `po.codemap` | `opus` |
| `po.blueprint` · `po.brief` | `fable` |
| `po.tasks` | `sonnet` |
| `po.ux_ui` · `arch.architect` | `fable` |
