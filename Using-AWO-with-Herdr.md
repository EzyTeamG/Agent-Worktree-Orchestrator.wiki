Use the Herdr TUI backend when you want to watch worker panes in separate Git checkouts. You can lead with either Codex or Claude Code. Herdr manages the interactive workspace, and AWO records the candidate commit and its verification. The [ten-second demo](Home) shows how those pieces fit together.
[![Watch the 10-second AWO demo](https://raw.githubusercontent.com/wiki/EzyTeamG/Agent-Worktree-Orchestrator/media/awo-herdr-demo.gif)](https://github.com/EzyTeamG/Agent-Worktree-Orchestrator/blob/main/awo-herdr-demo.mp4)
## Preview from a managed pane

1. Open a shell in a real Herdr TUI pane and enter your project's primary checkout.
2. Confirm a compatible Herdr TUI client and server (0.9.5 or newer), the AWO runner and your worker CLI. Authenticate the worker CLI in the environment you will use.
3. Put the [garden demo plan](Your-First-Run#create-the-demo-project) in the demo project or supply your own reviewed plan. Run the following commands from that project.

```bash
herdr --version
awo doctor --repo . --backend herdr
awo run --repo . --plan plan.json --backend herdr --dry-run
```

A successful explicit preview shows `backend` equal to `herdr`. Inspect `herdr_placement` for the source checkout, workspace selection and warnings. AWO checks the inherited Herdr session and its local socket. If the check fails, return to the managed pane and repeat `doctor`. The `auto` backend can select Native in a regular terminal. Use explicit `--backend herdr` when this run needs interactive panes.

## Follow a worker

When the placement and worker assignments are correct, repeat the run command without `--dry-run`. AWO opens worker workspaces in the background and verifies checkout placement before submitting the assignment. For a project with several primary workspaces, use its verified workspace ID with `--herdr-source-workspace ID` on both preview and launch.

| Workspace label | What to inspect |
| --- | --- |
| `RUNNING` | The task ID and checkout assigned to that worker. |
| `WAITING INPUT` | The worker question or permission dialog in the verified pane. |
| `DONE` | The worker turn has ended. Collection and checks may still be in progress. |
| `MERGED` | Changes have reached the local integration candidate. |
| `ACCEPTED` | Final QA passed on the candidate. Read its SHA in the report. |

## Return to a run

From the original Herdr session, use `awo report --repo . --run garden-notes` to inspect the saved workspace and checkout identities. If the run needs to continue, use `awo resume --repo . --run garden-notes`. If stop or prompt delivery is uncertain, inspect the original agent before submitting another assignment.

[Herdr backend guide](https://github.com/EzyTeamG/Agent-Worktree-Orchestrator/blob/v0.0.12/references/herdr-cli.md) · [Worktree placement](https://github.com/EzyTeamG/Agent-Worktree-Orchestrator/blob/v0.0.12/references/herdr-worktrees.md)
