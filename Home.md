<video controls src="https://raw.githubusercontent.com/EzyTeamG/Agent-Worktree-Orchestrator/main/awo-herdr-demo.mp4"></video>
Agent Worktree Orchestrator (AWO) gives each implementation worker its own Git checkout and branch. The CTO is the Codex or Claude Code session coordinating the run. AWO collects the changes on a local candidate branch and records which checks passed on that commit.

| Start here | What you will do |
| --- | --- |
| [Start with Codex](Your-First-Run#start-with-codex) | Preview a Codex worker from a Codex lead. |
| [Start with Claude Code](Your-First-Run#start-with-claude-code) | Preview a Claude worker from a Claude Code lead. |
| [Use Herdr](Using-AWO-with-Herdr) | Follow workers in a managed terminal workspace. |
| [Install or update](Install-and-Update) | Install the skill for your agent or add the terminal runner. |

![Ten-second demo showing two worker checkouts in Herdr and final QA on the candidate](https://raw.githubusercontent.com/wiki/EzyTeamG/Agent-Worktree-Orchestrator/media/awo-herdr-demo.gif)

This Herdr recording uses v0.0.11 and fixture workers to demonstrate the worktree and QA flow. For a copyable example with v0.0.12, try [Your First Run](Your-First-Run).

## When you have a project to run

- Set the worker CLI and the team's preferred way of working in [Choose Your Workers](Choose-Your-Workers).
- Check proposed branches against your repository's rules in [Git Policies and Worktrees](Git-Policies-and-Worktrees).
- Find a waiting task, recover a run or inspect a candidate in [Troubleshooting and Resume](Troubleshooting-and-Resume).

This wiki starts in English. Introductions in all seven project languages are available in the repository. Use the language links in the sidebar for the translated READMEs.

[Release notes for v0.0.12](https://github.com/EzyTeamG/Agent-Worktree-Orchestrator/releases/tag/v0.0.12)
