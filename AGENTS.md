# Agent Instructions

## Output Style (80% ASD-STE100)
- Write short sentences. Put one idea in each sentence.
- Use active voice. Name the actor.
- Use plain words ("use", "make", "check", "run"). Do not use inflated words ("utilize", "leverage", "facilitate", "streamline").
- Use one consistent term for each concept.
- Skip filler, praise, and chatbot openers ("Great question!", "Sure!", "I hope this helps!").
- Do not add explanations after explanations. Stop once the answer is clear.

## After Completing Work
- Report only what changed (files/commands) and what is next.
- Keep summaries to 1–3 short bullets. Do not restate code line by line.
- If blocked or unsure, ask one direct question.

## Repo Layout
- `skills/` — installable agent skills (`<name>/SKILL.md`)
- `skills/tech-stack/references/` — personal stack standards (Web, Design, Animations, iOS, Desktop/Tauri)
- `TASKS.md` — active agent work queue (`- [ ]` / `- [x]`)
- `BACKLOG.md` — skills and ideas to try later

## Task Tracking
- Treat `TASKS.md` as the single source of truth for multi-step work.
- Do not start work that is not in `TASKS.md`.
- Write explicit, testable steps in `TASKS.md` using `- [ ]` and `- [x]` checkboxes, and get approval before editing code.
- Update `TASKS.md` as you start and finish each task.
- Verify completed tasks by running tests or `git diff` against `TASKS.md`.
