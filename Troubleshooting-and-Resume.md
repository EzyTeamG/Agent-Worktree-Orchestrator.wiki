Start in the target project. List known runs with `awo status --repo .`. Copy the run ID you want to inspect. The examples use `garden-notes` from [Your First Run](Your-First-Run).

```bash
awo status --repo . --run garden-notes
awo report --repo . --run garden-notes
```

| What you see | First check | What to do next |
| --- | --- | --- |
| The agent knows AWO, but the terminal says `awo: command not found` | Check which Python environment is active. | Activate the runner's environment or install the Python package. [Install the runner](Install-and-Update#install-the-terminal-runner) |
| The selected coding CLI is missing | Use `awo doctor --repo . --backend native` with the same worker and fallback flags as the run. | Install the selected CLI or choose an approved alternative. Confirm the effective worker in a new dry run. |
| Both CTO session markers are present | Review which tool owns the lead session. | Supply the corresponding `--lead-provider codex` or `--lead-provider claude`. [Choose Your Workers](Choose-Your-Workers) |
| Preview reports a branch conflict | Compare each proposed worker and candidate branch with the project's declared patterns. | Resolve the mismatch under project policy and repeat the preview. [Git Policies and Worktrees](Git-Policies-and-Worktrees) |
| Git rejects a commit during a run | Read the hook rejection and branch in the report. | Preserve the checkout. Correct the reported cause, then resume the same run. |
| A task is queued or appears stalled | Inspect its `dispatch_wait`, dependencies and capacity in the report. | Release the relevant dependency or address the stated limit. |
| A worker is waiting for input | Read the task's `input_request`, including the request ID and available choices. | Reply to the exact request. A live Herdr permission dialog belongs in its verified pane. |
| A check failed | Read the recorded check, exit status and candidate or task SHA. | Reproduce the failure on the appropriate checkout and agree on the repair. Resume after its cause has been addressed. |
| A Herdr session changed, or cancellation was unconfirmed | Inspect the original workspace, pane, checkout and agent. | Reconcile their state in the original session before a retry. [Using AWO with Herdr](Using-AWO-with-Herdr) |

## Answer a waiting worker

For example, if task `note` is waiting on text request `1`, answer it with the following command. Substitute the actual task, request ID and answer from your report. For a multiple-choice request use `--choice N` with the displayed one-based option number.

```bash
awo answer --repo . --run garden-notes --task note --request-id 1 --text 'Use one line with a final newline.'
```

If the supervisor returned while waiting, resume the run. AWO reconciles the saved assignments and uses their recorded paths and providers.

```bash
awo resume --repo . --run garden-notes
```

## Find the result

In the report, look for the run status, `candidate_sha` and the final QA receipts. A worker finishing its edit and a candidate passing final QA are separate events. The accepted candidate remains local for review under your project's merge and release policy.

[Inspect and recover a run](https://github.com/EzyTeamG/Agent-Worktree-Orchestrator/blob/v0.0.12/references/cli-and-configuration.md#inspect-and-recover-a-run) · [Worker input](https://github.com/EzyTeamG/Agent-Worktree-Orchestrator/blob/v0.0.12/references/cli-and-configuration.md#handle-worker-input)
