# Contributing

We welcome contributions to Zeref OS! Key guidelines:

- **Skills & Agents:** Follow the structure in `AGENTS.md` and existing `SKILL.md` files. Always append to, rather than rewrite, existing sections to preserve history.
- **Validation:** Run `python3 scripts/zeref-validate.py` after any change. The CI will block merges if validation fails.
- **Branching:** Use feature branches. Changes to core specs (AGENTS.md, PRIVACY.md, etc.) should be reviewed carefully (see CODEOWNERS).
- **Pull Requests:** Describe your change clearly. Reference relevant design decisions if modifying architecture.
- **Licensing:** All contributions are under the MIT license (see LICENSE). Ensure any third-party code/snippets you add are compatible or credited.
- **Issue Tracker:** If you spot bugs or have feature requests, open an issue with the label “discussion” or “spec.”

Refer to **CONTRIBUTING.md** (in the repo) for detailed instructions. Let’s keep Zeref’s memory consistent and clean!
