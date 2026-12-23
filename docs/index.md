---
hide:
  - navigation
  - toc
---

<div class="fx-hero" markdown>
<div markdown>
<div class="fx-tags"><span class="fx-tag fx-tag--dark">v1.7</span><span class="fx-tag">Plugin for Claude Code</span></div>

# From the roadmap idea to reviewed, tested and shipped code.

<p class="fx-hero__lead">Agent factories for Claude Code with the team's tracker in the flow, specialized agents in isolated contexts and stopping points where a human decides.</p>

<div class="fx-actions" markdown>
[/factory:start](factories/start.md){ .md-button .md-button--primary }
[/factory:demo](factories/demo.md){ .md-button }
[How to install →](getting-started.md)
</div>
</div>
<div class="fx-steps">
<strong>First 5 minutes</strong>
<ol><li><div>Install from the plugin directory<span>or from the <code>correaschneider/ai-factory</code> marketplace (<a href="https://code.claude.com/docs/en/discover-plugins">how</a>)</span></div></li><li><div><code>/factory:start</code><span>see what it does where you are</span></div></li><li><div><code>/factory:demo</code><span>sample project, nothing to configure</span></div></li><li><div><code>/factory:init</code><span>when you want it on a real project</span></div></li></ol>
</div>
</div>

## The flow

<div class="fx-legend"><span>on by default</span><span class="fx-legend__opt">optional (off by default)</span></div>

<ol class="fx-flow" aria-label="Flow steps">
  <li class="fx-flow__start"><strong>Initiative</strong><span>your idea</span></li>
  <li><strong>Discovery</strong><span>interview</span></li>
  <li><strong>PO</strong><span>Stories</span></li>
  <li class="fx-flow__opt"><strong>UX/UI</strong><span>wireframes</span> <em class="fx-opt">optional</em></li>
  <li class="fx-flow__opt"><strong>Architect</strong><span>ADRs</span> <em class="fx-opt">optional</em></li>
  <li><strong>DEV</strong><span>code</span></li>
  <li><strong>CR</strong><span>review</span></li>
  <li><strong>QA</strong><span>evidence</span></li>
  <li class="fx-flow__opt"><strong>DevOps</strong><span>deploy</span> <em class="fx-opt">optional</em></li>
  <li class="fx-flow__done"><strong>Done</strong><span>shipped</span></li>
</ol>

Every role except the developer can be turned off in the `team` block of the config; the task always goes to the
next role that is on.

## What it solves

Asking an agent to "implement this feature" works for small tasks. In real work the same problems show
up: the agent skips the research, invents names that don't exist in the code, forgets the tracker,
tests too little and leaves no trace of what it decided.

The factory replaces the loose request with a **process**:

<div class="fx-cards" markdown>
<div class="fx-card" markdown><strong>Steps with defined input and output</strong>

Each step produces a Markdown artifact (research, code map, blueprint, technical plan, reports) and only moves forward if that artifact passes a *gate*.

</div>
<div class="fx-card" markdown><strong>One role per agent</strong>

Interviewer, researcher, UX/UI, architect, tech lead, developer, reviewer, QA, DevOps: each one runs in its own context, with the tools the role needs and nothing more.

</div>
<div class="fx-card" markdown><strong>The tracker is part of the flow</strong>

Stories are born in the tracker, the task changes status as the work progresses, comments record what was done, QA bugs become issues linked to the task.

</div>
<div class="fx-card" markdown><strong>Nothing is project-specific</strong>

Stack, paths, branches, tracker and statuses come from a configuration file per repository. The same factory serves projects in Laravel, NestJS, Angular or Next.js, with Jira, ClickUp, GitLab, GitHub or a Markdown kanban.

</div>
</div>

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
| [`/factory:ux`](factories/ux.md) | initiative or task id | flows, screen states and **wireframes** on a design canvas; visual specs with `--ui` <span class="fx-opt">optional</span> |
| [`/factory:arch`](factories/arch.md) | initiative or task id | components, contracts, data model and **ADRs**, with your approval <span class="fx-opt">optional</span> |
| [`/factory:ops`](factories/ops.md) | `setup`, task id or `deploy <env>` | pipelines, `ops` Stories and **deploys**, `auto` or with your approval per environment <span class="fx-opt">optional</span> |

## Where the human comes in

The factory automates the repetitive work, not the decisions:

<ol class="fx-stops" markdown>
<li markdown><span markdown="span">**Configuration:** `/factory:init` suggests, but only writes what you confirm.</span></li>
<li markdown><span markdown="span">**Doubts along the way:** any agent that is not sure returns `BLOCKED` with the question, and the orchestrator asks you instead of guessing.</span></li>
<li markdown><span markdown="span">**Discovery:** the interview asks you about the pain and the success criteria before anyone plans.</span></li>
<li markdown><span markdown="span">**Architecture:** with `team.architect.approval: human`, the design waits for your OK before the blueprint.</span></li>
<li markdown><span markdown="span">**Code review:** the CR factory recommends, but you are the one who approves or rejects, with the reason.</span></li>
<li markdown><span markdown="span">**Deploy:** environments marked `gated` deploy only after your yes.</span></li>
<li markdown><span markdown="span">**Priority:** the PO factory creates the stories in the backlog; sprint order is the team's decision.</span></li>
</ol>

## Next steps

- [Getting started](getting-started.md): install, generate the config and run the first initiative.
- [Concepts](concepts.md): config, contract, drivers, logical statuses and gates.
- [Configuration reference](reference/config.md): every key in `factory.config.md`.
