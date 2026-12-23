# CI Driver — GitLab CI (glab CLI)

**Selected when:** `config.devops.ci.driver: gitlab-ci`.
**Config keys:** `devops.ci.pipeline_dir` (usually the repo root, where GitLab's own pipeline file lives), `devops.environments`,
`devops.container`, `devops.registry`, `devops.vault.provider`, `stack.*.{build,test,lint}`, `scm.repos`.
**Access:** authenticated `glab` (`glab auth status`) with permission to run pipelines. The plugin only
uses the CLI's own login: it never opens the login's files and never prints a confidential value.

## Capabilities
| Op | How |
|---|---|
| C1 `scaffold_pipeline(kind, spec)` | edit the project's GitLab CI pipeline file (include `ci/factory-<kind>.yml` when the project splits files). `build`/`test`: stages from `config.stack` on merge requests and protected branches. `deploy`: one job per `devops.environments` key with `environment: <env>`; `deploy: gated` → `when: manual` (plus GitLab protected environments when the project uses them). CI/CD variables by name only. Reuse existing jobs; do not duplicate. |
| C2 `run_pipeline(ref, env?)` | `glab ci run --branch <ref> --repo <repo>` (deploy: add `--variables FACTORY_ENV:<env>`) → pipeline id as `run_id`. |
| C3 `pipeline_status(run_id)` | `glab ci get --pipeline-id <run_id> --repo <repo> --output json` → `created\|pending\|running` → `queued\|running`; `success` → passed; `failed\|canceled` → failed, with the failed jobs' names. |
| C4 `deploy(env, ref)` | C2 for `ref`, then play the deploy job of `<env>` when it is manual (`glab ci trigger <job-id>`), then C3 until it ends. Failed job log: `glab ci trace <job-id>` (summarize; never paste confidential values). |

## Fallback
No deploy job for `<env>` → **STOP** before C4 ("run `/factory:ops setup` first").
