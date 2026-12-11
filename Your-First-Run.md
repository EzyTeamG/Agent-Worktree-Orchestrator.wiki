In this example one worker creates `notes.txt`, and a final check verifies the text on the candidate commit. Start with the [terminal runner](Install-and-Update#install-the-terminal-runner) and an authenticated Codex or Claude Code CLI. The agent prompts below also assume you have installed the skill in the demo project.

## Create the demo project

In a directory where you keep test projects, run the following once. Git needs a configured author identity for the initial commit.

```bash
mkdir awo-first-run
cd awo-first-run
git init -b main
printf '# Garden notes\n' > README.md
git add README.md
git commit -m "Start garden notes"
```

Save the following as `plan.json` in the new project. The run identifier is `garden-notes`. The worker may write only `notes.txt`.

```json
{
  "run": "garden-notes",
  "worktree_limit": 3,
  "parallel_implementation": false,
  "tasks": [
    {
      "id": "note",
      "product": "garden",
      "seat": "EMP-008",
      "monitor": "EMP-007",
      "mode": "worktree",
      "status": "queued",
      "needs": [],
      "writes": ["notes.txt"],
      "prompt": "Create notes.txt with a single line: Water the basil. End the line with a newline."
    }
  ],
  "final_checks": [
    ["python3", "-I", "-c", "from pathlib import Path; assert Path('notes.txt').read_bytes() == b'Water the basil.\\n'"]
  ]
}
```

## Start with Codex

Open Codex in `awo-first-run`. Install the project skill there if needed, then send this prompt.

> Use agent-worktree-orchestrator. Validate plan.json and preview this run with the Native backend. Show me the worker CLI, the candidate branch and the checkout directory. Stop after the dry run.

With default preferences, the worker for `note` should be `codex`.

## Start with Claude Code

Open Claude Code in the same demo project with the skill installed. Send the same preview request.

> Use agent-worktree-orchestrator. Validate plan.json and preview this run with the Native backend. Show me the worker CLI, the candidate branch and the checkout directory. Stop after the dry run.

With default preferences, the worker for `note` should be `claude`. A client that has both tools installed still inherits the active CTO's CLI.

## Preview from a terminal

From the demo project's root, run the three checks below. In a separate terminal acting on behalf of a Claude CTO, append `--lead-provider claude` to each command. Use `codex` for a Codex CTO. With no recognized lead or project preference, the standalone default is Codex.

```bash
awo doctor --repo . --backend native
awo plan validate --repo . --file plan.json
awo run --repo . --plan plan.json --backend native --dry-run
```

| Preview field | Expected value with the demo defaults |
| --- | --- |
| `providers.note` | The selected CLI, `codex` or `claude` |
| `commit_policy.branches.workers.note` | `awo/garden-notes/note` |
| `commit_policy.branches.candidate` | `awo/garden-notes/integration` |
| `checkout_directory` | A path ending in `/.awo/worktrees/garden-notes` in a regular repository |
| `dry_run` | `true`. Workers and checkouts have not been created. |

## Run and inspect the candidate

When you are ready to start the worker, repeat the preview command with the same provider and backend options and remove `--dry-run`. For the demo's standalone defaults, use these commands.

```bash
awo run --repo . --plan plan.json --backend native
awo report --repo . --run garden-notes
git show awo/garden-notes/integration:notes.txt
```

After acceptance, look for `status` equal to `accepted`, the `candidate_sha`, and the final check result. The file on the candidate should read `Water the basil.` Your original branch stays available for review. If a run stops, keep its ID and open [Troubleshooting and Resume](Troubleshooting-and-Resume).
