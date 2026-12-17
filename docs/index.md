# Factory

**Agent factories for Claude Code** that take an idea from the roadmap to reviewed, tested code,
going through the team's task tracker. Each factory is an assembly line with fixed steps, specialized
agents in isolated contexts and **stopping points where a human decides**.

!!! tip "First 5 minutes"
    Install **Factory** from the Claude Code plugin directory, or from the `correaschneider/ai-factory`
    marketplace ([how to install plugins](https://code.claude.com/docs/en/discover-plugins)). Then, in a new Claude Code session: `/factory:start` to see
    what it can do where you are, or `/factory:demo`. It builds a sample project and runs the PO factory
    on it, with nothing to configure. When you want it on a real project: `/factory:init`.

```mermaid
flowchart LR
    I([Initiative]) --> DS[/factory:discover/]
    DS -->|discovery.md| PO[/factory:po/]
    PO -.->|optional| UX[/factory:ux/]
    PO -.->|optional| AR[/factory:arch/]
    PO -->|Epic + Stories in the tracker| DEV[/factory:dev/]
    DEV -.->|MR/PR opened| CR[/factory:cr/]
    DEV -->|next role that is on| QA[/factory:qa/]
    CR -->|approved| QA
    CR -->|rejected| DEV
    QA -->|everything passed| OPS[/factory:ops/]
    QA -->|failures| B([Bugs linked to the task])
    OPS -->|deployed| D([Done])
```

Every role except the developer can be turned off in the `team` block of the config; the task always goes to the
next role that is on.

## What it solves

Asking an agent to "implement this feature" works for small tasks. In real work the same problems show
up: the agent skips the research, invents names that don't exist in the code, forgets the tracker,
tests too little and leaves no trace of what it decided.

The factory replaces the loose request with a **process**:

- **Steps with defined input and output.** Each step produces a Markdown artifact (research, code map,
  blueprint, technical plan, reports) and only moves forward if that artifact passes a *gate*.
- **One role per agent.** Interviewer, researcher, UX/UI, architect, tech lead, developer, reviewer, QA, DevOps: each one
  runs in its own context, with the tools the role needs and nothing more.
- **The tracker is part of the flow.** Stories are born in the tracker, the task changes status as the
  work progresses, comments record what was done, QA bugs become issues linked to the task.
- **Nothing is project-specific.** Stack, paths, branches, tracker and statuses come from a
  configuration file per repository. The same factory serves projects in Laravel, NestJS, Angular or
  Next.js, with Jira, ClickUp, GitLab, GitHub or a Markdown kanban.

## The factories

| Command | Input | What it delivers |
|---|---|---|
| [`/factory:start`](factories/start.md) | — | what the factory can do in this project, what is ready and the next command |
| [`/factory:demo`](factories/demo.md) | folder (optional) | sample project + Markdown kanban and the PO factory running, nothing to configure |
| [`/factory:init`](factories/init.md) | project path | `docs/factory.config.md` with detected stack, tracker and git |
| [`/factory:po`](factories/po.md) | initiative name | triage and depth (`lean` brief · `standard` plan · `deep` research), then **Stories** in the tracker |
| [`/factory:dev`](factories/dev.md) | task id | technical plan, code on the branch, review, validated build and task in QA |
| [`/factory:qa`](factories/qa.md) | task id | test plan, backend and E2E tests, execution with video and **done** or **bugs** |
| [`/factory:cr`](factories/cr.md) | task id | review and security audit of the MRs/PRs, **human verdict**, comments and status |
| [`/factory:discover`](factories/discover.md) | `--project` or initiative | interview: the pain, success, scope, loose ends and the **keys and accounts** needed, with how to get them (on by default) |
| [`/factory:ux`](factories/ux.md) | initiative or task id | flows, screen states and **wireframes** on a design canvas; visual specs with `--ui` (optional role) |
| [`/factory:arch`](factories/arch.md) | initiative or task id | components, contracts, data model and **ADRs**, with your approval (optional role) |
| [`/factory:ops`](factories/ops.md) | `setup`, task id or `deploy <env>` | pipelines, `ops` Stories and **deploys**, `auto` or with your approval per environment (optional role) |

## Where the human comes in

The factory automates the repetitive work, not the decisions:

- **Configuration:** `/factory:init` suggests, but only writes what you confirm.
- **Doubts along the way:** any agent that is not sure returns `BLOCKED` with the question, and the
  orchestrator asks you instead of guessing.
- **Discovery:** the interview asks you about the pain and the success criteria before anyone plans.
- **Architecture:** with `team.architect.approval: human`, the design waits for your OK before the blueprint.
- **Code review:** the CR factory recommends, but you are the one who approves or rejects, with the reason.
- **Deploy:** environments marked `gated` deploy only after your yes.
- **Priority:** the PO factory creates the stories in the backlog; sprint order is the team's decision.

## Next steps

- [Getting started](getting-started.md): install, generate the config and run the first initiative.
- [Concepts](concepts.md): config, contract, drivers, logical statuses and gates.
- [Configuration reference](reference/config.md): every key in `factory.config.md`.
