# What Is Zeref

Zeref OS is the **persistent memory layer your AI tools should have had from day one**. It is a local-first, flat-file "operating system" for AI context. Each project gets its own Markdown-based wiki that:

- **Remembers across sessions:** Every conversation’s notes are appended to `memory/`. Your assistant can recall past decisions and facts by reading `memory/index.md`, `DECISIONS.md`, etc.
- **Works in any AI harness:** Zeref is harness-agnostic. It comes with stubs for Claude, Codex, Cursor, Gemini, and others. The canonical specification is `AGENTS.md`, and each tool’s plugin simply defers to it.
- **Is privacy-first:** By default, Zeref strips sensitive information (`REDACT.md`) and only shares data according to `SHARING_POLICY.md` (all off by default). Data never leaves your machine unless you explicitly enable it.
- **Surfaces contradictions:** If two facts conflict, the `memory-keeper` agent logs them in `memory/CONFLICTS.md` for you to resolve. It never hides disagreements.
- **Detects repeated work:** The `pattern-observer` agent watches `memory/patterns/PATTERNS.jsonl`. If it sees repeated manual steps (like using the same toolchain three times), it suggests automating them by drafting a new skill in `skills/drafts/`.
- **Supports collaboration:** `/sync-parent` lets a child workspace push approved changes (with history) to a parent wiki (e.g. from a feature branch to main).
- **Crosses harnesses seamlessly:** Using `/stop --handoff`, you can dump your session state into `STATE.json`, plus a `SUMMARY.md`, so you can pick up the conversation in another tool without losing context.

In essence, **Zeref OS is a context engine, not a standalone AI assistant.** It ensures your AI has consistent long-term memory and safe data handling across tools.

> *“Read once. Remember forever. Travel with you, not the tool.”*  
