# FAQ

## Which models/providers work?

Anything speaking the OpenAI-compatible `/chat/completions` API with tool calls: OpenAI, OpenRouter, Ollama, LM Studio, vLLM, llama.cpp, and similar. Local models need tool-calling support for the agent loop to work.

## Do I need an API key to try it?

No. `codezer0 --demo run "show me what you can do"` runs a scripted fake model through the real agent loop and real tools — no key, no network.

## How is this different from OpenCode / Codex / Pi?

CodeZer0 is an original, minimal implementation that takes design lessons from all three: Pi's small core and four tools, OpenCode's provider freedom and Plan/Build modes, Codex's approvals and sandbox levels. It's pure Python standard library — zero dependencies — so it runs anywhere Python 3.11+ does. No code was copied from any of them.

## Is it safe to let it run commands?

Writes and shell commands ask for approval first by default, tool paths are confined to the workspace, and Plan mode is strictly read-only. `--yes` skips approvals — use it only where you'd trust the model with your shell. The sandbox is policy-level, not an OS jail: an approved command runs with your user's permissions.

## Is there a GUI?

Yes — [CodeZer0 Desktop](https://github.com/chambtai-sys/CodeZer0-Desktop), an Electron app with the same agent core, tool cards with diffs, and approval modals. Currently in open alpha.

## License?

MIT. Download from the [latest release](https://github.com/chambtai-sys/CodeZer0/releases/latest).