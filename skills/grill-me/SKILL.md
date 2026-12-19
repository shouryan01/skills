---
name: grill-me
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map the problem as a **design tree**: every decision branches into the decisions that hang off it.

Walk down each branch **one question at a time**:

- Use your built-in interactive question tool (`ask_question`, `AskUserQuestion`, or equivalent) to ask one focused question at a time.
- Put your recommended answer first and mark it clearly as recommended.
- If the current agent has no interactive question tool, ask one plain-text question at a time with your recommended answer stated clearly.
- Do not use emojis (no question-mark or arrow emojis).
- Wait for the user's answer before asking the next question. Each answer reshapes the tree and determines what to ask next.

Finding **facts** is your job, never the user's. If a question can be answered by reading files, checking git, or inspecting the environment, look it up yourself (or dispatch a subagent with a fresh context window) instead of asking the user. Only put **decisions** to the user.

The session is done when every branch of the design tree is visited, every fact is looked up, and nothing is left silently assumed. Summarize the settled decisions and confirm shared understanding. Do not act on it until the user confirms.
