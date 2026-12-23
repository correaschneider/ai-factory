# Getting started

> **Just want to try it?** Install the plugin (step 1) and run `/factory:demo` (step 2). The prerequisites below
> are for using the factory on a real project.

## Prerequisites

- **Claude Code** installed.
- **A git repository** for the project, with backend, frontend or both.
- **Access to the tracker** where the tasks live:
    - Jira, ClickUp or GitLab: the tracker's MCP server configured in Claude Code;
    - GitHub Issues: the `gh` CLI, authenticated;
    - `markdown` driver: nothing, the tasks are files in the repository itself.
- **The code host CLI**, if you are going to use the CR factory: `glab` (GitLab) or `gh` (GitHub), already authenticated.
- **Docker**, if the QA factory is going to bring up the local stack to run the tests.

## 1. Install the plugin

Install **Factory** from the Claude Code plugin directory, or add the `correaschneider/ai-factory` marketplace and
install the `factory` plugin as described in Claude Code's guide to
[discovering and installing plugins](https://code.claude.com/docs/en/discover-plugins).

Open a new Claude Code session. The commands show up as `/factory:init`, `/factory:po`,
`/factory:dev`, `/factory:qa` and `/factory:cr`.

!!! tip "Updating later"
    Update the plugin the same way you installed it ([guide](https://code.claude.com/docs/en/discover-plugins)). The new version takes effect from
    the next session.

## 2. See it work in 5 minutes: `/factory:demo`

```text
/factory:demo
```

It creates `./factory-demo` with a sample project, a Markdown kanban as the tracker and a ready config, then
offers to run the PO factory on a sample initiative. No tracker, MCP server or Docker needed. Details on the
[demo page](factories/demo.md).

## 3. Generate the project config

Inside the repository:

```text
/factory:init
```

`/factory:init` reads the project (lockfiles, `package.json`, `composer.json`, `docker-compose`, git remote,
docs folders) and writes `docs/factory.config.md`. Whatever it cannot infer safely is marked as `TBD`,
with the reason next to it. When it has a guess backed by evidence (for example, a framework outside the
known list), it asks before writing.

Before configuring, `/factory:init` runs the **Discovery interview** (say "skip" to skip): a few short rounds about
the product and its users, and a checklist of the keys, tokens and accounts the factory will need, with how to get each
one. It also asks which roles your team has (the `team` block): Discovery, PO, UX/UI, Architect, tech lead, developers,
code review, QA, CR and DevOps.

Review the file, fill in the `TBD`s and **commit it**: the config is part of the project and applies to the whole team.

!!! warning "The rule that trips people up the most"
    The `qa_gate` (ready for QA) and `in_qa` (QA in progress) statuses must be **different** in your
    tracker. If they are the same, the factory cannot tell a task waiting for QA from one already being tested.
    The same applies to `review_gate` and `in_review` in the CR factory.

## 4. Run an initiative end to end

```text
/factory:po Login with Google
```

The PO factory first interviews you about the initiative when it is not clear yet (Discovery), then triages it and suggests a depth; at `deep` it researches how the market solves the problem, maps what already exists in the code, writes the
blueprint and creates **1 Epic + 1 Story per feature** in the tracker. Everything goes into
`docs/initiatives/login-with-google/`.

Review the blueprint and the stories. Then, one story at a time:

```text
/factory:dev APP-012
```

With UX/UI or the Architect on, their steps run inside the PO pipeline (wireframes, `architecture.md` and ADRs).

The DEV factory plans, implements, reviews, validates the build and hands the task to the next role that is on
(`review_gate`, `qa_gate` or `done`). If the team's flow has code review on MR/PR:

```text
/factory:cr APP-012
```

And, finally:

```text
/factory:qa APP-012
```

The QA factory writes and runs the tests, records the evidence and closes the task, or opens bugs linked to it.
With DevOps on, the task goes to `ready_to_deploy` instead, and the deploy follows each environment's rule:

```text
/factory:ops deploy staging APP-012
```

## 5. Choose the models (optional)

Each role has a default model (judgment on `fable`, volume on `opus`, mechanical tasks on `sonnet`).
To change it for a single run only:

```text
/factory:dev APP-012 --model dev.developer=fable
```

Or permanently for the project, in the `models:` block of the config. Details in
[Models per role](reference/models.md).
