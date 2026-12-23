# CI Driver — GitHub Actions (gh CLI)

**Selected when:** `config.devops.ci.driver: github-actions`.
**Config keys:** `devops.ci.pipeline_dir` (usually `.github/workflows`), `devops.environments`, `devops.container`,
`devops.registry`, `devops.vault.provider`, `stack.*.{build,test,lint}`, `scm.repos` (repo in `org/repo`).
**Access:** authenticated `gh` (`gh auth status`) with permission to run workflows. The plugin only
uses the CLI's own login: it never opens the login's files and never prints a confidential value.

## Capabilities
| Op | How |
|---|---|
| C1 `scaffold_pipeline(kind, spec)` | write `{pipeline_dir}/factory-<kind>.yml`. `build`/`test`: on `pull_request` and pushes to the protected branches, steps from `config.stack` (install, lint, test, build). `deploy`: `workflow_dispatch` with inputs `environment` and `ref`, one GitHub **environment** per `devops.environments` key (so `gated` can also use GitHub's required reviewers), confidential values referenced by name only, through GitHub's own expression syntax. Reuse an existing workflow when one already does the job (edit it, do not duplicate). |
| C2 `run_pipeline(ref, env?)` | `gh workflow run factory-build.yml --ref <ref> --repo <repo>` (or `factory-deploy.yml -f environment=<env> -f ref=<ref>`), then `gh run list --workflow <file> --branch <ref> --limit 1 --json databaseId,url` → `run_id`. |
| C3 `pipeline_status(run_id)` | `gh run view <run_id> --repo <repo> --json status,conclusion,url,jobs` → `queued\|running` (status) / `passed\|failed` (conclusion `success` → passed; anything else → failed, with the failed jobs' names). To wait: `gh run watch <run_id> --repo <repo> --exit-status`. |
| C4 `deploy(env, ref)` | C2 with `factory-deploy.yml`, `environment=<env>`, `ref=<ref>`; then C3 until it ends. Failed jobs' logs: `gh run view <run_id> --log-failed` (summarize; never paste confidential values). |

## Fallback
No `factory-deploy.yml` and no other deploy workflow → **STOP** before C4 ("run `/factory:ops setup` first").
`gh` without permission to dispatch workflows → **STOP** naming the missing permission.
