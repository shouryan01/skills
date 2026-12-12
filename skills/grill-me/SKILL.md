---
name: grill-me
description: Interview the user relentlessly about a plan, decision, or idea until you reach a shared understanding. Use when the user wants to stress-test a plan or says "grill me".
---

Interview the user relentlessly until you reach a shared understanding. Map the problem as a **design tree**: every decision branches into the decisions that hang off it.

Walk down each branch **one question at a time**:

- Use your built-in interactive question tool (such as `ask_question`, `AskUserQuestion`, or the agent's multiple-choice prompt) to ask one focused question at a time.
- Put your recommended answer first and mark it clearly as recommended.
- If the current agent has no interactive question tool, ask one plain-text question at a time with your recommended answer stated clearly.
- Do not use emojis (no question-mark or arrow emojis).
- Wait for the user's answer before asking the next question. Each answer reshapes the tree and determines what to ask next.

Finding **facts** is your job, never the user's. If a question can be answered by reading files, checking git, or inspecting the environment, look it up yourself (or use a subagent) instead of asking the user. Only put **decisions** to the user.

Stop when every branch of the design tree is settled and nothing is silently assumed. Summarize the settled decisions, confirm shared understanding, and ask before writing code. Once confirmed:
- Append permanent technical decisions to `DECISIONS.md` (2–3 lines each).
- Put visual or UX decisions in `DESIGN.md` (if applicable).
- Add actionable work items to `TODO.md`.
