# factory — agent factories for Claude Code

Config-driven **agent factories** that take an idea from the roadmap to reviewed, tested code, with your task
tracker in the loop. Each factory is an assembly line with fixed steps, specialized agents in isolated
contexts and **stopping points where a human decides**.

📖 **Documentation (English / Português):** https://correaschneider.github.io/ai-factory-site/

## First 5 minutes

Install **Factory** from the Claude Code plugin directory, or add the `correaschneider/ai-factory` marketplace and
install the `factory` plugin as described in Claude Code's guide to [discovering and installing plugins](https://code.claude.com/docs/en/discover-plugins).

Open a new Claude Code session. `/factory:start` tells you what the factory can do where you are; to see it
running, run:

```text
/factory:demo
```

It creates `./factory-demo` with a sample project, a Markdown kanban as the tracker and a ready config, then
runs the PO factory on a sample initiative: research, code map, blueprint, and an Epic with Stories in the
kanban. No tracker, MCP server or Docker needed.

When you want it on a real project, open the repository and run `/factory:init`.

## The factories

| Command | What it does |
|---|---|
| `/factory:start` | What the factory can do in this project right now, what is ready, and the next command |
| `/factory:demo [folder]` | Sample project + Markdown kanban, then the PO factory on a sample initiative |
| `/factory:init [path]` | Generates the project's `docs/factory.config.md` (detects stack, tracker and git) |
| `/factory:po <initiative>` | Triage (duplicates, depth) → a lean brief, a standard plan or the deep research pipeline → Stories in the tracker |
| `/factory:dev <task>` | Tech lead → developer → code review → self-test → doc sync → QA handoff |
| `/factory:qa <task>` | Test plan → backend and E2E tests → run with evidence → done, or bugs |
| `/factory:cr <task>` | Review and security audit of the task's MRs/PRs, human verdict, comments and status |
| `/factory:discover --project\|<initiative>` | Discovery (on by default): interviews you about the pain, clears loose ends and lists the keys and accounts needed, with how to get them |
| `/factory:ux <initiative\|task>` | UX/UI (optional role): flows, screen states and wireframes on a design canvas; visual specs with `--ui` |
| `/factory:arch <initiative\|task>` | Architect (optional role): components, contracts, data model, ADRs, with your approval |
| `/factory:ops setup\|<task>\|deploy <env>` | DevOps (optional role): creates and runs pipelines, deploys (`auto` or with your approval per environment) |

**Your team, your roles.** The `team` block of the config turns roles on and off: Discovery, PO, UX/UI, Architect, tech lead,
developers, code review, QA, CR and DevOps. Without it the factory runs as it always did. The PO can be off (tasks go
straight to `/factory:dev`), and the task always moves to the next role that is on (DEV → CR → QA → DevOps).

Nothing is project-specific: everything comes from each repository's `docs/factory.config.md`, whose schema is
in [`CONTRACT.md`](CONTRACT.md). Drivers cover Jira, ClickUp, GitLab, GitHub and a Markdown kanban as trackers,
GitLab and GitHub as code hosts, Cypress or Playwright for E2E, GitHub Actions or GitLab CI for pipelines and deploy,
and claude.ai Artifacts (design canvas) for wireframes.

**Language:** the plugin's instructions are in English; everything it writes (artifacts, tracker and MR
comments, messages) follows `language` in the config, for example `en` or `pt-BR`.

## Layout

```
commands/   orchestrators (what shows up in the menu)
agents/     DEV, Architect and DevOps workers (factory:dev-*, factory:arch-architect, factory:ops-devops)
workers/    Discovery/PO/UX/QA/CR workers (read by path, not in the menu)
drivers/    trackers/{jira,clickup,gitlab,github,markdown} · scm/{gitlab,github} · e2e/{cypress,playwright}
            ci/{github-actions,gitlab-ci} · design/{claude-artifacts}
CONTRACT.md config schema, abstract operations, required keys and models per role
```

To try a local clone without installing, load its folder with Claude Code's plugin directory option (see the same guide).

## What the plugin runs, sends and fetches

The plugin is text only (commands, agents and instructions in Markdown): no hooks, no MCP server, no scripts
of its own and no dependencies to install. Everything it does goes through Claude Code's own tools, under the
permissions the user configured, and always inside the project it runs in:

- **Reads and writes the project's repository:** reads `docs/factory.config.md` and the code; writes artifacts
  to `docs/initiatives/<name>/` (research, blueprint, plans and QA reports). The DEV factory edits code and may
  commit and push as the config says; the QA factory creates test files.
- **Runs local commands:** `git`, the code host CLIs `glab` (GitLab) and `gh` (GitHub), the build and tests
  defined in the config (`docker compose`, `pnpm`, `composer`, `phpunit`, `cypress`, `playwright`, etc.) and
  an HTTP status check on the config's own `env.app_url`/`env.api_url`, for smoke tests.
- **Talks to the task tracker** the user configured (Jira, ClickUp, GitLab Issues or GitHub Issues), through the
  MCP server or CLI the user already installed: reads tasks, creates epics, stories and bugs, comments and changes
  status. With the `markdown` driver everything stays in files in the repository.
- **Comments on merge/pull requests** through `glab`/`gh`, in the CR factory, only after the human verdict.
- **Searches the web** (PO factory, market research step, `deep` depth only) with Claude Code's search tools.
- **Runs pipelines and deploys** (DevOps role, only when `team.devops.enabled`): dispatches and follows runs with
  `gh`/`glab` on the code host the user configured; environments marked `gated` deploy only after the user's yes.
  Confidential values stay in the CI's own vault: the plugin refers to them by name and never reads or writes them.
- **Creates a design canvas** (UX/UI role or PO wireframes, only when the claude.ai Artifacts connector is available
  in the session): a private artifact of the user; otherwise the wireframes go to a Markdown file.

No data goes anywhere other than the tracker, code host and design tool the user configured. Actions that change the
tracker or post MR comments go through the gates described in each command.

## Privacy

The plugin has no server, account or data collection of its own, and sends no data to the plugin author or to
third parties chosen by the author. Full text: [privacy policy](https://correaschneider.github.io/ai-factory-site/privacy/)
· [terms of use](https://correaschneider.github.io/ai-factory-site/terms/).

<a id="privacidade"></a>Questions or requests about privacy:
[github.com/correaschneider/ai-factory/issues](https://github.com/correaschneider/ai-factory/issues).

## License

MIT — see [LICENSE](LICENSE).
