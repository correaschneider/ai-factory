# /factory:ops

<span class="fx-opt">optional role · off by default</span>

Optional role **DevOps** (`team.devops.enabled: true` + the `devops` block): creates and runs pipelines and deploys.
Tools are configurable: the CI driver (`github-actions`, `gitlab-ci`) does the real calls.

```text
/factory:ops setup
/factory:ops <task-id>
/factory:ops deploy <env> [task-id]
```

| Mode | What it does |
|---|---|
| `setup` | scaffolds or extends build, test and deploy pipelines on a branch, then commits and opens an MR as `dev.commit.push` says |
| `<task-id>` | implements an `ops` Story (pipeline, container, IaC, monitoring) and hands off like the DEV factory |
| `deploy <env>` | runs the deploy of `<env>`; `gated` environments wait for your yes; `final: true` moves the task to `deployed` |

## Triggers
QA (task to `ready_to_deploy`) and CR (approved, when it is the last role) deploy every environment whose `trigger`
is `qa_done` or `cr_approved`: `auto` right away, `gated` after your yes. Whether production needs approval is set
per project and per environment.

## Safety
Secrets are referenced by name only. No `push --force`, no commits on protected branches, no `apply`/`destroy`
outside the CI pipeline. A failed deploy is diagnosed; the fix goes in an MR, never a re-deploy on its own.
