# Repository Overview

This repository contains Symphony, a service for turning issue-tracker work into
isolated autonomous coding-agent runs. The root-level `SPEC.md` is the
language-agnostic contract. The current runnable reference implementation lives
under `elixir/`.

## What We Work On Now

Current development in this repository is centered on the Elixir/OTP
implementation of Symphony:

- polling configured trackers for eligible work;
- creating one workspace per issue;
- launching Codex in app-server mode inside that workspace;
- giving Codex tracker-native tools when the selected adapter supports them;
- tracking active, completed, retried, and blocked runs;
- exposing logs, a JSON API, and an optional Phoenix LiveView dashboard;
- keeping behavior aligned with the repository-level service spec.

For most code changes, start in `elixir/lib/symphony_elixir/` and use
`SPEC.md`, `elixir/README.md`, and `elixir/WORKFLOW.md` as the governing docs.

## Top-Level Layout

- `README.md` introduces Symphony and points to the demo, spec, and Elixir setup.
- `SPEC.md` defines the service model, component boundaries, scheduler behavior,
  workspace expectations, tracker integration contracts, and observability
  requirements.
- `docs/` holds supporting notes and smoke-test artifacts.
- `.github/workflows/` contains CI, PR description linting, and release
  workflows.
- `elixir/` contains the prototype implementation, tests, runtime workflow
  template, and release configuration.

## Elixir Implementation Map

- `elixir/lib/symphony_elixir.ex` starts the OTP application and supervision
  tree.
- `elixir/lib/symphony_elixir/cli.ex` is the executable entrypoint used by
  `./bin/symphony`.
- `elixir/lib/symphony_elixir/workflow.ex` and
  `elixir/lib/symphony_elixir/workflow_store.ex` load and reload `WORKFLOW.md`.
- `elixir/lib/symphony_elixir/config.ex` and
  `elixir/lib/symphony_elixir/config/schema.ex` turn workflow front matter into
  typed runtime settings.
- `elixir/lib/symphony_elixir/orchestrator.ex` owns polling, dispatch,
  reconciliation, retries, blocked-run state, and runtime accounting.
- `elixir/lib/symphony_elixir/workspace.ex` creates and cleans per-issue
  workspaces and runs workspace lifecycle hooks.
- `elixir/lib/symphony_elixir/agent_runner.ex` prepares a workspace, builds the
  issue prompt, starts Codex, and continues turns while the issue remains active.
- `elixir/lib/symphony_elixir/codex/` implements the Codex app-server bridge and
  dynamic tracker tool execution.
- `elixir/lib/symphony_elixir/tracker.ex` defines the tracker adapter boundary.
- `elixir/lib/symphony_elixir/{linear,github,jira,asana,gitlab}/` contain
  provider adapters, clients, and agent-tool implementations.
- `elixir/lib/symphony_elixir_web/` contains the optional Phoenix observability
  surface, including the dashboard and `/api/v1/*` endpoints.
- `elixir/lib/mix/tasks/` contains local validation helpers such as
  `mix specs.check`, `mix pr_body.check`, and `mix workspace.before_remove`.

## Runtime Flow

1. Start the executable with a workflow file, for example
   `./bin/symphony ./WORKFLOW.md`.
2. `Workflow` reads YAML front matter for runtime config and a Markdown prompt
   template for agent instructions.
3. `Config` validates tracker, workspace, hooks, Codex, logging, and server
   settings.
4. `Orchestrator` polls the configured tracker adapter for active issues.
5. `Workspace` creates an isolated directory for the selected issue and runs
   configured hooks.
6. `AgentRunner` renders the prompt and starts a Codex app-server session in the
   issue workspace.
7. Tracker-native dynamic tools, such as `linear_graphql` or `github_api`, are
   bound at session start and executed host-side with configured credentials.
8. The orchestrator records progress, handles retries or blocked-input signals,
   and optionally publishes status to the dashboard and JSON API.

## Development Workflow

From `elixir/`:

```bash
mise trust
mise install
mise exec -- mix setup
mise exec -- mix build
make all
```

Useful focused checks:

```bash
mix specs.check
mix test
mix format --check-formatted
mix pr_body.check --file /path/to/pr_body.md
```

The main quality gate is `make all`, which runs setup, build, format checking,
linting, test coverage, and dialyzer through the `elixir/Makefile`.

## Change Guidance

- Treat `SPEC.md` as the cross-language contract and update it when behavior
  changes meaningfully.
- Keep workflow-policy changes in `elixir/WORKFLOW.md`.
- Prefer config access through `SymphonyElixir.Config` instead of ad-hoc
  environment reads.
- Preserve workspace safety: Codex turns should run in issue workspaces, not in
  the source repository.
- Keep orchestrator changes narrow and test startup, reload, restart, retry, and
  cleanup behavior when touching stateful paths.
