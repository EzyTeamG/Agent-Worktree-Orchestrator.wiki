Choose the CLI that will do the implementation separately from the method it will use. A Codex CTO can assign a Claude Code worker, and a Claude Code CTO can assign a Codex worker. Either CLI can implement directly, plan first or follow your team's documented process.

## Choose a worker CLI

AWO applies this round's choice first, then the project settings in `awo.toml`, then the user configuration. With default preferences, implementation workers inherit the recognized CTO session. In a standalone terminal AWO uses `agents.default` when it cannot identify a lead.

| What you want | How to select it |
| --- | --- |
| Codex CTO with Codex workers, or Claude CTO with Claude workers | Keep the default, or use `--worker-provider lead`. Both CLIs may be installed. |
| One CLI for all implementation workers | Use `--worker-provider codex` or `--worker-provider claude`. |
| The CLI named on each task | Use `--worker-provider plan` and set `provider` on those tasks. Unspecified tasks inherit the lead or standalone default. |
| Per-task assignments with Claude as the default for the others | Use `--worker-provider claude --allow-mixed-providers`. |
| An alternative when the selected executable is missing | Set `--fallback-provider claude` or `codex`. The default is `none`. |

Use `--lead-provider` to identify the actual CTO in a separate terminal or resolve ambiguous session markers. Use `--worker-provider` to change the assignment.

## Override a project for one round

Suppose your team normally works in Claude Code, uses Claude workers and follows the workflow in its repository instructions. Save the following in the project-root `awo.toml`, combining these keys with any existing sections.

```toml
[agents]
worker_provider = "claude"
fallback_provider = "none"

[execution]
work_method = "project"
```

From the Claude CTO session, preview a single Codex round using the plan in [Your First Run](Your-First-Run).

```bash
awo run --repo . --plan plan.json --backend native --worker-provider codex --work-method direct --dry-run
```

With the Codex CLI installed, expect `lead_provider` to remain `claude`, `providers.note` to be `codex` and `work_method` to be `direct`. The next new run without those flags uses the project preferences again.

## Choose a work method

| Method | What the worker does |
| --- | --- |
| `auto` | Follows an assigned workflow. Otherwise it implements a clear task directly and checks a consequential uncertain assumption before editing. |
| `direct` | Implements the assignment and runs the relevant checks. |
| `plan` | Outlines changes, reviews acceptance criteria, states the goal and implements in one session. |
| `verify` | Plans, performs a read-only check of a consequential assumption, records how it affects the goal, then implements. |
| `project` | Follows the workflow in your repository instructions and the assignment. |

## Confirm a fallback

For a round that prefers Codex and permits Claude when the Codex executable is missing, preview with `--worker-provider codex --fallback-provider claude`. Check `providers` for the actual selection and `provider_fallbacks` for any substitution. To require Codex even if the project has a saved fallback, pass `--fallback-provider none`. Authentication failures and errors after launch remain with the selected assignment. A resumed run keeps its recorded route and method.

[Provider and work-method reference for v0.0.12](https://github.com/EzyTeamG/Agent-Worktree-Orchestrator/blob/v0.0.12/references/cli-and-configuration.md#choose-worker-providers)
