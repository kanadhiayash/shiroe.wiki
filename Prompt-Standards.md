# Prompt Standards

Zeref OS specifies how your AI assistant should be prompted to respect the memory and context rules. For example:

1. **Reading Order:** Always present the AI with the important files in sequence:
   - `AGENTS.md` (the master spec).
   - `memory/hot.md` (recent conversation).
   - `memory/index.md` (project overview).
   - `PRIVACY.md` (global mode).
   - `REDACT.md` (sensitive terms to strip).
   - Then any relevant wiki pages (e.g. a skill doc or project specs).

   This order is enforced by harness configs (see `.aider.conf.yml.example` and `.windsurfrules`).

2. **Return Format:** Skills and agents should return outputs in a structured JSON (`STATE.json` with fields like `chat`, `answer`, `action`, etc.) so that Zeref can parse updates to memory, patterns, or handoffs.

3. **Privacy Enforcement:** Prompts must allow `privacy-guardian` to check each input. For instance, before giving the AI an exact email or API key, ensure that you’re in `mode: exact` in `PRIVACY.md`. Otherwise use abstract placeholders.

4. **Explicit Actions:** Zeref emphasizes explicit actions. If you want to flag a skill for review, the AI should use the `/review-skill` command. Human review is required for decisions flagged in `CONFLICTS.md` or new skills drafted.

5. **Team Collaboration:** When using a team pack, the initial prompt should include the team role descriptions from `team-packs/*.md`. Each agent’s name and role guides its behavior (e.g. “Researcher” vs “Reviewer”).

Following these standards ensures consistent behavior across different LLMs and tools.
