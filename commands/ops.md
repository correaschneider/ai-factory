---
description: Factory OPS — DevOps: create pipelines, implement ops Stories and deploy to the configured environments
argument-hint: setup | <task-id> | deploy <env> [task-id] [--model role=value]
---
# Factory OPS — Orchestrator of the DevOps role (generic/config-driven)

Creates and runs the project's pipelines and deploys. Tools come from `config.devops` and the CI driver in
`${CLAUDE_PLUGIN_ROOT}/drivers/ci/<driver>.md`. **You are the only one who talks to the tracker and the human**; the
worker is the agent `factory:ops-devops`.

## ARGUMENTS: $ARGUMENTS
- `setup` → scaffold or extend the build/test/deploy pipelines.
- `<task-id>` → implement an `ops` Story (pipeline, container, IaC, monitoring).
- `deploy <env> [task-id]` → run the deploy of `<env>`; with a task, deploy its branch/merge and move its status.
Empty → ask which one.

---

## STEP 0 — Config, team and driver
1. Read `docs/factory.config.md`. Missing → **STOP** ("Run `/factory:init`").
2. Resolve `TEAM` (`${CLAUDE_PLUGIN_ROOT}/CONTRACT.md` → "Team resolution"). `on(devops)` false → **STOP**
   ("DevOps is off; set `team.devops.enabled: true` and the `devops` block").
3. Validate the `devops` keys (CONTRACT → "DevOps"): `ci.driver`, `ci.pipeline_dir`, `environments` (each with
   `deploy` ∈ `auto|gated` and `trigger` ∈ `qa_done|cr_approved|manual`). Missing/`TBD`/invalid → **STOP**.
4. Load `${CLAUDE_PLUGIN_ROOT}/drivers/ci/{config.devops.ci.driver}.md` (missing → **STOP**: "create the driver") and the
   tracker driver. With a task: `tracker.status.{ready_to_deploy,deployed}` must exist and be distinct.
5. Models (`ops.devops`) and output language: as in the other factories.

---

## SETUP
1. Branch `ops/pipelines` from `config.git.dev_base` in the affected repo (never on `config.git.protected`).
2. Agent `factory:ops-devops` with `mode: setup`. **Gate:** files changed under `devops.ci.pipeline_dir`, checks passed.
3. Commit with `config.git.commit_format` (type `ci`), push and open an MR/PR according to `config.dev.commit.push`
   (`manual` → do not push; tell the human).
4. Report: files, how to verify, **confidential values and variables the project must create (names only)**.

## TASK (`ops` Story)
Same mechanics as `/factory:dev` STEP 0 (fetch, status gate `backlog|in_progress`, branch from `dev_base`,
transition to `in_progress`), then agent `factory:ops-devops` with `mode: task` (+ the initiative's
`architecture.md` when it exists). `UPSTREAM_BUG` → escalate. Then commit/push as in DEV STEP 5 and hand off with
`next_after(dev)` (CR/QA review the pipeline change like any code).

## DEPLOY `<env>` [task]
1. `<env>` must be a key of `devops.environments` (otherwise **STOP** listing the keys).
2. With a task: `task = tracker.fetch(id)`; status must be `ready_to_deploy` (otherwise **WARN** and ask). `ref` =
   the base branch after merge (`config.git.base_branch`) or the task branch, as the human confirms when unclear.
   Without a task: `ref` = `config.git.base_branch`.
3. **Approval:** `devops.environments.<env>.deploy == gated` → show env, ref, task and the last pipeline status and
   ask **Deploy / Cancel**. Never deploy a `gated` environment without an explicit yes. `auto` → go on.
4. `run_id = ci.deploy(env, ref)` (C4) and follow `ci.pipeline_status(run_id)` (C3) until it ends.
5. **Passed** → with a task: `tracker.comment(task, env + ref + run url)`; if `environments.<env>.final: true` →
   `tracker.transition(task → deployed)`, else it stays in `ready_to_deploy`.
   **Failed** → agent `factory:ops-devops` with `mode: diagnose`; fixable in the pipeline → commit on a branch and
   open an MR (never re-deploy on your own); application bug → `tracker.create_child_bug` linked to the task.
   Comment the outcome on the task either way.

## Called by other factories (trigger)
QA (when it moves a task to `ready_to_deploy`) and CR (approved, when it is the last role on) read
`devops.environments`: every environment whose `trigger` matches (`qa_done` / `cr_approved`) runs **DEPLOY** above
for that task — `auto` right away, `gated` only after the human's yes. `manual` environments are only listed as the
next command.

### Final report
```markdown
## Factory OPS — {setup|task id|deploy env} — {date} — {config.project}
| Step | Status | Detail |
Run: <url> · Ref: <ref> · Env: <env> (auto|gated, approved by <human|auto>) · Task status: <before> → <after>
Vault entries to create (names): <list or none>
```

## RULES
- Only runs with `team.devops.enabled: true`.
- **Never** deploy a `gated` environment without the human's explicit yes in this run.
- **Never** write, print or commit a confidential value; names only.
- **Never** `push --force`, never commit on protected branches, never run `apply`/`destroy` outside the CI pipeline.
