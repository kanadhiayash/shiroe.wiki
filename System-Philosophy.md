# System Philosophy

Zeref OS is designed with these core principles in mind:

- **Local-first memory:** The canonical state is a set of Markdown files on disk (`memory/`). Zeref never assumes a central database; you own the data.
- **Privacy-by-default:** On every write, `privacy-guardian` enforces the rules in `PRIVACY.md` and `REDACT.md`. By default, no sensitive data is saved or shared.
- **Append-only and audit-able:** Memory logs (`memory/hot.md`, `memory/index.md`, snapshots) are append-only. Every entry is timestamped and, when modified, preserved in history or conflict logs.
- **Human-in-the-loop:** Zeref surfaces conflicts and open questions to the user instead of auto-resolving them. This “controversy-first” approach ensures you decide on final answers.
- **Minimalist start, layered growth:** On startup, only core agents load. Skills and teams activate on demand (e.g. you run `/team research`). This **“pay as you grow”** model keeps initial overhead low.
- **Modular & transparent:** Every agent, skill, and command is explicitly defined in Markdown (see `AGENTS.md`). This transparency helps with explainability and customization.
- **Portability:** You can move your project wiki folder between machines or tools without re-creating context. Zeref’s design ensures *your memory is tool-agnostic*.
