Preview a plan from the primary checkout before dispatch. In the output, inspect `commit_policy.branches`, any reported conflicts or hooks, and `checkout_directory`.

```bash
awo run --repo . --plan plan.json --dry-run
```

## Match your branch policy

With no declared policy, AWO creates dedicated worker branches and a separate integration candidate. For the garden demo these are `awo/garden-notes/note` and `awo/garden-notes/integration`.

If the project already approves separate namespaces for workers and candidates, put the matching prefixes and allowed patterns in its root `awo.toml`. For example:

```toml
[commit_policy]
worker_prefix = "automation/workers"
candidate_prefix = "automation/candidates"
worker_branches = ["automation/workers/*"]
candidate_branches = ["automation/candidates/*"]
```

The demo now proposes `automation/workers/garden-notes/note` and `automation/candidates/garden-notes/integration`. The lists match full branch names. An omitted list uses the AWO default for that stage. An empty list disallows the stage.

**If your project permits commits only on `dev`**, declare `worker_branches = ["dev"]` and `candidate_branches = ["dev"]` under `[commit_policy]`. Preview then reports the conflicting proposed branches and exits with a failure before workers start. The project owner can decide whether to authorize a compatible branch policy. Keep the hook active and revise the configuration only when it reflects that decision.

## Understand a hook warning

A preview can check declared branch rules. It reports active commit hooks as unverified because Git executes them when creating the commit on the destination branch. If a hook rejects a commit, read the branch and rejection in the report. AWO preserves the checkout for inspection. After the cause is resolved under project policy, resume the existing run. See [Troubleshooting and Resume](Troubleshooting-and-Resume).

## Find an existing checkout

| Situation | Where to look |
| --- | --- |
| New run in a repository with a primary checkout | `<primary-checkout>/.awo/worktrees/<run>/`, including runs started from a linked checkout. |
| Run created with the older layout | Use the paths in its saved report. Resume, plan repair and cleanup keep the recorded paths. |
| Bare repository | The external worktree layout is used. Inspect the reported path. |
| A tracked path or symlink occupies the generated location | Inspect the collision and resolve ownership before dispatch. Keep project staffing and skill files in `.awo/` under the project's normal tracking rules. |

If needed, a real run adds the specific worktree directory rule to Git's local `info/exclude`. Previewing leaves that file untouched. For an accepted run, preview cleanup before deciding what to retire.

```bash
awo cleanup --repo . --run garden-notes --dry-run
```

[Commit policy](https://github.com/EzyTeamG/Agent-Worktree-Orchestrator/blob/v0.0.12/references/cli-and-configuration.md#declare-the-projects-commit-policy) · [Worktree layout](https://github.com/EzyTeamG/Agent-Worktree-Orchestrator/blob/v0.0.12/references/cli-and-configuration.md#locate-the-runs-worktrees)
