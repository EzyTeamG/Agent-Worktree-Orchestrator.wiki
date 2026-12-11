For Codex or Claude Code to read the AWO instructions, install the **agent skill** in your target project. To run commands such as `awo doctor`, also install the **Python runner**. You can use the runner directly from a terminal.

## Install the agent skill

**With Skills CLI.** From your project's root, run the following command and select the agent you use if prompted.

```bash
skills add EzyTeamG/Agent-Worktree-Orchestrator --skill agent-worktree-orchestrator
```

**With the project installer.** In the target project's root, save its path. Clone the release into a separate tools directory of your choice. The following example uses your home directory and expects the source directory name to be available.

```bash
AWO_PROJECT="$(git rev-parse --show-toplevel)"
git clone --branch v0.0.12 --depth 1 https://github.com/EzyTeamG/Agent-Worktree-Orchestrator.git "$HOME/awo-source-v0.0.12"
AWO_SOURCE="$HOME/awo-source-v0.0.12"
python3 "$AWO_SOURCE/scripts/install_project.py" --repo "$AWO_PROJECT" --dry-run
python3 "$AWO_SOURCE/scripts/install_project.py" --repo "$AWO_PROJECT"
```

The installer uses an installed `skills` command when available. When it is absent, the installer copies the bundled files directly from the checkout and works without Node.js. Add `--agents codex` or `--agents claude` to select one client. Add `--use-npx` only when you want the installer to invoke Skills CLI through npx. The Python installer defaults to both clients.

| Client | Confirm this file exists in your project |
| --- | --- |
| Codex | `.agents/skills/agent-worktree-orchestrator/SKILL.md` |
| Claude Code | `.claude/skills/agent-worktree-orchestrator/SKILL.md` |

Start a fresh session in that project and ask it to use `agent-worktree-orchestrator`. [Skills.sh listing](https://www.skills.sh/ezyteamg/agent-worktree-orchestrator/agent-worktree-orchestrator)

## Install the terminal runner

For Native execution, use Linux, Python 3.11 or newer, Git 2.38 or newer, and the authenticated worker CLI you intend to use. From the trusted v0.0.12 checkout, run the following in your shell.

```bash
python3 -m venv "$HOME/.venvs/awo-v0.0.12"
. "$HOME/.venvs/awo-v0.0.12/bin/activate"
python3 -m pip install .
awo --version
```

Expect version `0.0.12`. Keep the environment active for the first-run example. [Your First Run](Your-First-Run)

## Update an existing project skill

From a trusted AWO source checkout, replace the target path with your own. First review the release returned by the check. Use the second command if that release is v0.0.12 and you approve it.

```bash
python3 scripts/update_skill.py --repo /path/to/project --scope project --check-only
python3 scripts/update_skill.py --repo /path/to/project --scope project --approved-version v0.0.12
```

The updater rechecks the release, backs up the installed files and reports the backup location. It uses the installed Skills CLI when available and otherwise fetches the approved tag for the traditional copy. A failed update restores the backed-up files. If you installed the Python runner as well, install the new Python package in its virtual environment and confirm its version separately. [Update, rollback and migration details](https://github.com/EzyTeamG/Agent-Worktree-Orchestrator/blob/v0.0.12/references/project-bootstrap.md)
