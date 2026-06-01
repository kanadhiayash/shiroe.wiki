# Decision Log

This page summarizes key architectural decisions made during Zeref’s development.

- **D1: Memory Architecture** — Decided to use one canonical markdown wiki per project, with child wikis pushing summaries to a parent. (See [Decisions.md](https://github.com/kanadhiayash/zeref-os/blob/main/memory/DECISIONS.md) for details.)
- **D2: Local-first Approach** — Data is stored on the user’s machine, not in a cloud service. We enforce this via `SHARING_POLICY.md = all-off` by default.
- **D3: Privacy Model** — Implemented three modes (abstract, exact, local-only) to give users control over data fidelity. This ensures by default no PII is written out.
- **D4: Single-Writer Guarantee** — Only `memory-keeper` can write to memory files. This prevents race conditions in logs.
- **D5: Agents vs. Skills** — Separated logic into always-on “agents” (background roles) and on-demand “skills” (triggered tasks). This modularity keeps the system extensible.
- **D6: Team Packs Limit** — Capped team packs at 4 agents to avoid coordination overhead. This balances power of multi-agent work with manageability.
- **D7: Versioning Reset** — The project was renamed from v4.x to v1.0.0 to mark a stable public release after extensive iterating.

Each decision (and more) is documented in the **Decision Log** (`docs/wiki/Decision-Log.md`) with context and rationale.

