# Personal Agent Skills

Personal AI coding agent skills, installable via [`skills`](https://github.com/vercel-labs/skills) ([skills.sh](https://skills.sh)).

## Included Skills

- [**`grill-me`**](skills/grill-me/SKILL.md) — Stress-test a plan, decision, or idea one question at a time using the interactive question tool (with plain-text fallback). Adapted from [grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md).
- [**`to-spec`**](skills/to-spec/SKILL.md) — Turn the current conversation into a structured spec saved to the spec folder, with no interview.
- [**`prototype`**](skills/prototype/SKILL.md) (from `mattpocock/skills`) — Build throwaway prototypes fast to test logic or UI.

## Installing

```bash
# Install all skills interactively
npx skills add shouryan01/skills

# List available skills
npx skills add shouryan01/skills --list

# Install a specific skill
npx skills add shouryan01/skills --skill <skill-name>

# Install globally
npx skills add shouryan01/skills -g
```
