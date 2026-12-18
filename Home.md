# CodeZer0 Wiki

**The coding agent from zero.** A small, provider-agnostic coding agent CLI written in pure Python (standard library only — zero dependencies). It reads your code, edits files, runs commands, and shows its work, with approvals where they matter and a read-only plan mode when you just want to think.

CodeZer0 is an original implementation inspired by three excellent agents:

- **[Pi](https://github.com/earendil-works/pi)** — radical minimalism: a small core, four core tools (`read`, `write`, `edit`, `bash`), a tiny system prompt, JSONL sessions.
- **[OpenCode](https://opencode.ai)** — provider-agnostic: any OpenAI-compatible endpoint, including local models; Plan vs Build modes; `AGENTS.md` project context; sessions.
- **[Codex](https://github.com/openai/codex)** — approval-gated shell execution, sandbox levels, clear diffs, headless one-shot mode for CI.

No code was copied from any of them; the design lessons were.

## Pages

- [[Getting Started]] — install, offline demo, first real run
- [[FAQ]] — providers, safety, sessions

## Features

- **Any model, anywhere** — OpenAI, OpenRouter, Ollama, LM Studio, vLLM, llama.cpp: anything speaking `/chat/completions` with tool calls.
- **Four core tools + two** — `read`, `write`, `edit`, `bash`, plus `grep` and `list_files`. Paths are confined to the workspace root.
- **Plan / Build modes** — plan is strictly read-only; build can act.
- **Approvals & sandbox** — `read-only`, `workspace-write`, `full-access`; writes and shell commands ask first unless you say `--yes`.
- **Sessions** — append-only JSONL under `~/.codezer0/sessions`, resumable with `--continue` / `--session <id>`.
- **Project context** — `AGENTS.md` (or `CODEZER0.md`) loads automatically; `@path/to/file` inlines a file into your prompt.
- **Offline demo** — `--demo` runs a scripted fake model through the real agent loop and real tools. No API key, no network.
- **Zero dependencies** — Python 3.11+ standard library only.

## Links

- [Repository](https://github.com/chambtai-sys/CodeZer0)
- [Latest release](https://github.com/chambtai-sys/CodeZer0/releases/latest) — v0.1.0 (wheel + sdist)
- [CodeZer0 Desktop](https://github.com/chambtai-sys/CodeZer0-Desktop) — the GUI companion
- License: MIT