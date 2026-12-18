# Getting Started

## Install

```bash
# pipx (recommended)
pipx install git+https://github.com/chambtai-sys/CodeZer0.git

# or pip
pip install git+https://github.com/chambtai-sys/CodeZer0.git

# or from a clone
git clone https://github.com/chambtai-sys/CodeZer0.git
cd CodeZer0
pip install -e .
```

No install at all also works: `python -m codezer0` from the repo root. Requires Python 3.11+; zero dependencies.

## Try the offline demo first

The demo lists your workspace, writes a small Python program, edits it, and runs it — scripted fake model, real agent loop, real tools, no API key:

```bash
codezer0 --demo run "show me what you can do"
```

## First real run

```bash
export CODEZER0_API_KEY=your-key-here
codezer0                                  # interactive REPL
codezer0 "fix the failing test in tests/test_tools.py"
codezer0 run --plan "how would you add caching to this codebase?"
codezer0 doctor                           # check your setup
```

## Modes and safety

- **Plan mode** (`--plan`) is strictly read-only — the agent can look, not touch.
- **Build mode** can act, but writes and shell commands ask for approval first (unless `--yes`).
- **Sandbox levels:** `read-only`, `workspace-write` (default), `full-access`. Tool paths are confined to the workspace root unless you explicitly lift that.

## Project context

Put an `AGENTS.md` (or `CODEZER0.md`) in your workspace and CodeZer0 loads it automatically. Reference a file inline with `@path/to/file`.

## Sessions

Sessions are append-only JSONL under `~/.codezer0/sessions`. Resume with `--continue` or `--session <id>`.