# /factory:init

Generates the project's **`docs/factory.config.md`**. It is the first command to run in a new repository: all
the other factories stop at STEP 0 if the config doesn't exist.

```text
/factory:init [project-path]
```

Without an argument, it uses the current directory.

## What it does

```mermaid
flowchart TD
    A[STEP 0<br/>config already exists?] -->|yes| Q{overwrite,<br/>fill in TBD<br/>or abort?}
    A -->|no| B
    Q --> B[STEP 1<br/>detect stack, CI, IaC]
    B --> DI[STEP 0.5<br/>Discovery interview]
    DI --> C[STEP 2<br/>tracker: driver + statuses]
    C --> D[STEP 2.5 · 2.6<br/>confirm suggestions + team]
    D --> E[STEP 3<br/>write the config]
    E --> F[STEP 4<br/>validate and report]
```

1. **Pre-check.** Confirms it is a repository. If the config already exists, shows its beginning and asks whether to
   overwrite, fill in only the `TBD`s or abort.
2. **Stack, read-only.** Detects language, framework, ORM, tests, E2E and build from evidence:
    - `composer.json` + `artisan` → Laravel;
    - `package.json` with `@nestjs/*`, `next` or `@angular/core` → NestJS, Next.js or Angular;
    - lockfile → package manager (`pnpm`, `yarn`, `npm`, `composer`);
    - `.gitmodules` and project folders → layout (`single`, `multi-repo`, `monorepo-submodule`);
    - `docker-compose` → containers, ports, `env.app_url` and `env.api_url`;
    - git remote and branches → `git.base_branch`, `git.dev_base`, protected branches;
    - `docs/` → where the CodeBase and the conventions are.
3. **Tracker.** Proposes the driver based on the remote and the repository structure and **confirms it with you**, because
   it is the highest-impact choice. Then it fills in the logical status map.
4. **Suggestions.** A framework outside the known list is not left blank: the command gathers evidence
   (runtime dependencies, `start` script, characteristic config files, manifests from other
   languages) and asks. With two or more pieces of evidence it becomes a suggestion; with one, a weak candidate.
5. **Writes** the config in the contract format.
6. **Validates** the required keys and says, per factory, what is missing for it to run.

## Discovery and team

- **Discovery interview** (on by default; say "skip" to skip): short rounds about the product, its users and
  constraints, plus a checklist of the keys, tokens and accounts the factory will need, with how to get each one. Its
  facts become suggestions for `product` and `team`; it writes `docs/discovery.md`. Never asks for a secret value.
- **Team:** one round asking which roles are on (Discovery, PO, UX/UI, Architect, tech lead, developers, code
  review, QA, CR, DevOps), with follow-ups only for what you turned on: UI stage and design system for UX/UI,
  approval mode for the Architect, CI driver and environments for DevOps (production suggested as `gated`).
- **DevOps tooling detection:** `.github/workflows/`, `.gitlab-ci.yml`, `*.tf`, `Pulumi.yaml`, `Dockerfile`,
  `helm/`/`k8s/` and deploy jobs become suggestions for the `devops` block.

## How it handles what it doesn't know

`/factory:init` **doesn't make up values**. Four possible outcomes for each key:

| Situation | What goes into the config |
|---|---|
| inferred safely | the concrete value |
| guess you confirmed | the concrete value |
| unconfirmed guess | `TBD   # suggestion: "X" — evidence: package.json:dependencies.x, …` |
| no evidence | `TBD   # no evidence` |

When a factory finds a `TBD` with a suggestion, it stops and **shows the suggestion**, so you only need to confirm it.

## Report

At the end, a table with the detected stack, the chosen driver, the list of pending `TBD`s and whether each factory
can already run (for example: "QA: postponed, missing `tests.layout.frontend`"), the roles on and off, and the access
still missing from the Discovery checklist (names only).
