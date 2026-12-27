# codeframe-cli

> [!IMPORTANT]
> **This is not the CodeFRAME CLI.** CodeFRAME lives at [frankbria/codeframe](https://github.com/frankbria/codeframe)
> and is installed from PyPI as `codeframe-ai` (`uv tool install codeframe-ai`), which provides the `cf` and
> `codeframe` commands. This repository is a separate, earlier experiment that borrowed the name. None of its code
> went into CodeFRAME, and it's dormant: no feature work since January 2026, Dependabot updates only.

## What it is

A small personal tool that keeps [Traycer AI](https://traycer.ai) issue planning moving when Traycer is rate
limited. It started as a "Traycer queue manager" and was renamed in its last week of development.

1. **Scan** (`cf issues create-plan --global`). It looks through your repositories' open issues for Traycer's
   rate-limit comments and queues those issues in a local SQLite database (`traycer_queue.db`).
2. **Process** (`cf issues process`). It works out free Traycer slots from the rate-limit history (15 slots,
   about one every 30 minutes). For each free slot, it unassigns and reassigns `GITHUB_USERNAME` on a queued issue,
   which prompts Traycer to plan the issue again.
3. **Watch** (`cf issues view [--live]`, `cf issues status`). A Rich terminal dashboard of the queue.
4. **Check** (`cf repos health`). It checks cron, the database, slots and the GitHub CLI.

`cf repos status`, `cf issues create-plan --repo` and the "coming soon" objects (PRs, ideas) aren't implemented.

## What it changes

- **Your GitHub issues.** Processing changes assignees on real issues with your token, and GitHub records each
  change on the issue. The token needs the `repo` scope. It posts no comments or labels.
- **Your crontab.** `install_crontab.sh` **replaces your whole crontab** with its two jobs: process every
  32 minutes, scan daily at 02:00. Any other cron jobs you have are removed. Run it only on a machine where that's
  fine, or add the lines from `crontab.example` by hand.
- **Local files.** The SQLite queue and log files.

## Running it

Nobody else can install it as it stands:
- The `codeframe` wrapper, the `run_*.sh` scripts, `install_crontab.sh`, `crontab.example` and `traycer-dashboard`
  contain hard-coded absolute paths from the author's machine.
- It isn't published to PyPI.

To try it, run the Python module directly from a checkout:

```bash
uv venv && source .venv/bin/activate
uv pip install -e ".[dev]"
mkdir -p logs
export GITHUB_TOKEN=...       # repo scope
export GITHUB_USERNAME=...    # the account it assigns
python -m codeframe.cli --help
```

Nothing reads `.env` (`.env.example` lists the two variables), so export them in your shell. The slot count also
calls the GitHub CLI (`gh search issues`), so install `gh` and sign in.

Don't install its `codeframe` wrapper as `cf` on a machine that has CodeFRAME (`codeframe-ai`): the two commands
would collide.

## More

- [`CODEFRAME_API.md`](CODEFRAME_API.md), [`ROADMAP.md`](ROADMAP.md), [`SPEC_READINESS.md`](SPEC_READINESS.md) and
  [`specs/`](specs/) are design notes for plans that were never built.
- [`README_DASHBOARD.md`](README_DASHBOARD.md) covers the terminal dashboard.

## License

No license file is included. The previous README showed an AGPL-3.0 badge, but no licence text was ever added.
