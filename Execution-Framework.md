# Execution Framework

Zeref OS itself is not a software service but a **framework of prompts and rules** that an AI harness follows. There is no central daemon; the harness (Claude, Cursor, etc.) enforces Zeref’s rules according to `AGENTS.md`. Key aspects:

- **Commands as Entry Points:**  
  Users interact via slash commands, e.g. `/zeref-os:start` begins a setup interview, `/team build` starts a team, `/stop --handoff` ends a session. Each command triggers the harness to consult the relevant portion of `AGENTS.md` and `commands/*.md`.
- **Prompt Guidelines (reading order):**  
  When an AI session starts, the harness should provide context in this order:  
  1. `AGENTS.md` (system spec)  
  2. `memory/hot.md` (recent chat log)  
  3. `memory/index.md` (project overview)  
  4. `PRIVACY.md` (privacy rules)  
  5. `REDACT.md` (what to redact)  
  6. Relevant skill-specific docs or memory pages as needed.  
  This ensures the AI always sees the latest state and knows the rules. (Example: the Aider config example in `.aider.conf.yml.example` enforces this.)
- **Skill Execution:**  
  When a trigger phrase is detected in the conversation (e.g. “detect patterns”, “generate hypothesis”), the harness refers to `skills/<skill>/SKILL.md` and runs the associated prompt/chain.  
- **Memory Writes:**  
  Only the `memory-keeper` agent can append to files. In practice, the harness must bundle any new facts or notes into a JSON payload (see `STATE.json` schema) that the AI returns, which Zeref’s scripts then log.
- **Extensibility:**  
  The framework supports adding new skills or agents by creating a new `SKILL.md` or agent section and re-running `zeref-validate.py`. The system ensures consistency: for example, adding a skill requires updating `registry/zeref-skill-registry.json`.
