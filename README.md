# Personal Agent Skills

Personal collection of reusable AI coding agent skills, installable via [`skills`](https://github.com/vercel-labs/skills) ([skills.sh](https://skills.sh)).

## Installing Skills

Install all skills interactively into a project:

```bash
npx skills add shouryan01/skills
```

List available skills in this repository:

```bash
npx skills add shouryan01/skills --list
```

Install a specific skill:

```bash
npx skills add shouryan01/skills --skill <skill-name>
```

Install globally across all projects:

```bash
npx skills add shouryan01/skills -g
```

## Repository Structure

```text
skills/
└── <skill-name>/
    ├── SKILL.md        # Required: YAML frontmatter + instructions
    ├── scripts/        # Optional: helper scripts
    └── references/     # Optional: reference docs or templates
```

## Adding a New Skill

Create a new directory under `skills/<skill-name>/` with a `SKILL.md` file (or scaffold one with `npx skills init`):

```markdown
---
name: my-skill
description: Brief description of what this skill does and when an agent should use it.
---

# My Skill

Instructions for the agent.
```

Commit and push to `main`—new skills are immediately available via `npx skills add shouryan01/skills`.
