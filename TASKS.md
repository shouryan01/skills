# Tasks

- [ ] Edit `skills/grill-me/SKILL.md` to ask one question at a time via the interactive question tool (`ask_question`, `AskUserQuestion`, or equivalent, with plain-text fallback) and remove `❓` and `➡️` emojis.
- [ ] Update `skills/grill-me/agents/openai.yaml` `short_description` to reflect one-by-one questioning.
- [ ] Delete `.gitignore`.
- [ ] Create self-contained user-invoked skill `skills/setup/` (`SKILL.md`, `agents/openai.yaml`, and `references/AGENTS.template.md` / `references/DESIGN.template.md`) that interviews one question at a time, scaffolds `AGENTS.md` and `DESIGN.md`, and skips `DESIGN.md` when a project has no UI.
- [ ] Simplify `AGENTS.md` to keep only `# Agent Instructions` and `## Output Style (80% ASD-STE100)`.
- [ ] Update `README.md` to revise the `grill-me` entry and list `setup`.
- [ ] Verify changes with `git diff` and `git status` against this checklist.
