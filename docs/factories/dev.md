# /factory:dev

Takes **a task from the backlog to the QA handoff**: plans, implements, reviews, validates the build, syncs the
code documentation and hands the task to the next role that is on (`review_gate`, `qa_gate` or `done`).

```text
/factory:dev <task-id> [--depth lean|standard|deep] [--model role=value]
```

The orchestrator is the only one that talks to you and to the tracker. The workers are plugin **agents**
(`factory:dev-*`), each with the tools of its role and nothing beyond that.

## Depth

The task carries the depth the PO chose (label `depth:*` on the task or its epic); `--depth` overrides it. Tasks
without the label run `deep`, the full pipeline, unless `dev.default_depth` says otherwise.

| Step | `lean` | `standard` | `deep` |
|---|---|---|---|
| Tech Lead | skipped: the task body (and the brief) is the plan | short plan: impact map, subtasks, checklist | full |
| Developer | yes | yes | yes |
| Code Review | only for a **sensitive diff**: more than `dev.lean_review_lines` (300) lines, or auth, RLS, migrations/DDL, data-deleting SQL, payments, secrets, `dev.sensitive_paths` | yes | yes |
| Self Test | yes | yes | yes |
| Doc Sync | only when the task lists doc changes or the diff touches documented areas | yes | yes |

Any agent can return `ESCALATE` when the work turns out bigger or more sensitive than the depth assumed; the
orchestrator stops and asks whether to raise it. Skipped steps are named in the final report.

## Team switches inside DEV

- **Tech lead off** (`team.tech_lead.enabled: false`): every depth plans like `lean`, from the task body.
- **Code review off**: the review step never runs, not even on a sensitive lean diff; the report says so.
- **Developer scopes** (`team.devs`): a task that needs a scope that is off stops and says so.
- **UX/UI on demand:** with UX/UI on, a task that adds a screen or changes a flow and has no wireframe gets one from
  the [UX/UI role](ux.md) before the developer starts (from `team.ux_ui.from_depth`; never in `lean`).
- **Architecture escalation:** when the tech lead finds a decision about the system (new component, data store,
  integration, public contract), it returns `ESCALATE: architecture:`; with the [Architect](arch.md) on, it designs and
  you approve before the plan is redone. With it off, you decide.

## Pipeline (`deep`)

```mermaid
flowchart TD
    P[0 · Preparation<br/>config, task, branch, stack] --> TL[1 · Tech Lead<br/>technical plan]
    TL --> D[2 · Developer<br/>backend and frontend in parallel]
    D --> CR[3 · Code Review]
    CR -->|REJECTED| D
    CR -->|APPROVED| ST[4 · Self Test<br/>build and boot-check]
    ST -->|FAILED| D
    ST -->|PASSED| DS[Doc Sync]
    DS --> F[5 · Commit and handoff<br/>task → next role on]
```

The doc sync can run **before the review** or **after the self test**, according to `dev.doc_sync_order`.

### 0. Preparation

1. Validates the config and loads the tracker driver.
2. Reads the task. It must be in `backlog` or `in_progress`; in any other status, the factory stops and warns you
   (it may be rework or a return from QA).
3. Discovers the **branch** through the driver: in some trackers it comes from a convention, in others from a field
   of the task. The factory never assumes the format.
4. Discovers which repositories the task touches (backend, frontend or both). If it can't tell, it asks.
5. Brings up the stack, if `docker.ensure_up` is on.
6. Saves the work in progress of each repository in a named **stash** (preserves it, doesn't discard it).
7. Moves the task to `in_progress`.
8. Checks out the branch, or creates it from `git.dev_base`.

### 1. Tech Lead: the plan

Agent **without `Edit` and without `Bash`**: by construction it doesn't write code or run commands; it only reads and writes the
plan. It reads the CodeBase before opening code and, if the task belongs to an epic, also reads research, codemap and
blueprint.

=== "Story"
    - summary of what the PO asked for and of the acceptance criteria;
    - **impact map** with the real names from the code: entities, services, jobs, endpoints, migrations,
      pages, components to reuse;
    - technical approach and risks (cache, performance, data boundaries, security);
    - subtask plan, **marking what is backend and what is frontend**;
    - validation checklist.

=== "Bug"
    - diagnosis: symptom, expected behavior, reproduction steps;
    - **root cause with `file:line`**, tracing the flow from the request down to the database;
    - **surgical fix** plan and the side effects to watch for;
    - acceptance criteria and checklist.

### 2. Developer: the code

Implements **only its own scope** (`backend`, `frontend` or `both`), following the stack's patterns and reusing what
already exists. With `dev.developer_split: true` and a task that touches both sides, the orchestrator spins up
**two instances in parallel**, one per repository. The frontend implements against the contract the tech
lead defined, without waiting for the backend.

The developer **doesn't edit `docs/`** and **doesn't commit**. If the current branch is not the expected one or is protected, it
returns `BLOCKED` instead of creating a branch on its own.

### 3. Code Review

Agent **without `Edit`**: it points out, it doesn't fix. It reviews the diff against the plan and the project's patterns:

- 🔴 **critical**, blocks: stack architecture, validation, **authorization** on the endpoint, *scoping* by
  owner or tenant, persistence, error handling, secret in the code, improper commit;
- 🟡 **important**: duplication of what already exists, the area's pattern, reuse of helpers;
- 🟢 suggestion and 📄 documentation.

`REJECTED` goes back to the developer with the list of `file:line` and **only the scope that needs fixing**. Each
round trip spends one of the `dev.retries` attempts; once they run out, the factory stops and calls you.

### 4. Self Test

Validates that the implementation **compiles and boots**: runs `stack.backend.build` (migrate, cache, routes…) and
`stack.frontend.build`, plus the lint if configured. Checks that the new artifacts show up, such as a new route
in the listing.

Builds a **"Self-test result"** section with the build result and a **manual validation checklist**
derived from the acceptance criteria. The orchestrator posts that section on the task.

The formal test suite is informational here; the one that really runs it is the QA factory.

### Doc Sync

Keeps the **CodeBase maps** aligned with the code: for each changed file, it updates the
corresponding map (entities, services, routes, components) with a surgical edit, without rewriting the document.
According to `dev.commit.by`, it either commits code and docs itself, or just leaves the edits on disk.

### 5. Commit and handoff

- **`dev.commit.by: pipeline`**: the orchestrator makes the selective commit with `git.commit_format`.
- **`dev.commit.by: doc_sync`**: the doc sync has already committed (including the submodule pointer, if any).
- **Push** according to `dev.commit.push`: `manual` doesn't push; `mr` opens the Merge Request.
- Moves the task to the **next role that is on**: `review_gate` (CR), else `qa_gate` (QA), else `done`. Without
  the `team` block it is `qa_gate`, as before.

## Guarantees

- Never commits to or creates branches in `git.protected`; never `push --force`.
- Any `BLOCKED` from an agent becomes **a question for you**; nobody makes up an answer.
- The developer never touches `docs/`; only the doc sync writes to the maps.

## Default models

| Role | Model |
|---|---|
| `dev.tech_lead` · `dev.code_reviewer` | `fable` |
| `dev.developer` | `opus` |
| `dev.self_test` · `dev.doc_sync` | `sonnet` |
