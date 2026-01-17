# Claude Code Skills

A collection of skills for [Claude Code](https://claude.ai/claude-code).

## Structure

Skills are organized by namespace:

```
skills/
├── namespace/
│   ├── skill-name.md
│   └── another-skill.md
└── other-namespace/
    └── skill.md
```

Each skill file uses frontmatter for metadata:

```markdown
---
name: skill-name
description: Brief description of when to use this skill
---

# Skill content here
```

## Usage

Skills can be invoked in Claude Code using the format `namespace:skill-name`.

## Adding Skills

1. Create a new `.md` file in the appropriate namespace directory
2. Add frontmatter with `name` and `description`
3. Write the skill content

## License

MIT
