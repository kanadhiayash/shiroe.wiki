# Agent Orchestration

Zeref OS defines **6 always-on agents** (listed in `AGENTS.md`). These agents monitor or act in the background **every session**. They are not separate processes here, but logical roles that the hosting AI tool enforces:

- `memory-keeper` – Only agent allowed to write to memory files. Handles all reads/writes and logs each entry. Ensures **single-writer consistency**.
- `privacy-guardian` – Checks `PRIVACY.md` and `REDACT.md` before any write. Strips PII and enforces global `SHARING_POLICY.md` (default off). Prevents forbidden data leaks.
- `sync-coordinator` – Activates on commands like `/start`, `/stop`, or `/sync-parent`. Manages file system permissions and orchestrates syncing memory to parent workspaces.
- `evidence-curator` – Grades each new memory entry with metadata (confidence, recency, provenance). Helps downstream review agents or users trust the info.
- `pattern-observer` – Always watches `memory/patterns/PATTERNS.jsonl`. If the same tools/tasks repeat (e.g. “deploy to S3” happens >3 times), it flags this. It then drafts a new skill in `skills/drafts/` for automation (requires manual review).
- `handoff-orchestrator` – Triggers on `/stop --handoff` or model switches. It gathers the session state into `STATE.json`, a human-readable `SUMMARY.md`, and plans “what’s next” in `NEXT.md`, so another agent or human can continue.

**Agent Activation:** Most agents run silently, but some act on triggers/commands. For example, `sync-coordinator` only works when you run `/sync-parent`. `pattern-observer` only reacts when a pattern threshold is crossed. This **progressive activation** means Zeref scales its overhead to the task.

**On-demand Teams:** The 6 team packs (solo, build, research, red, audit, ship) each define a multi-agent configuration. For instance, `/team research` might launch 3 agents (e.g. a researcher, a writer, and a reviewer) with a coordinated prompt design. Outputs from all agents go into `team/research/` folder for later review.

**Note:** Zeref does not auto-run agents in parallel on its own. It relies on the hosting harness to execute commands. The `/team`, `/start`, `/stop`, etc. commands are how you invoke or end these agents. All orchestrations are **explicit** rather than on a fixed schedule.
