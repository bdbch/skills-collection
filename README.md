# skills-collection

A collection of Agent Skills following the open [Agent Skills](https://agentskills.io) format and compatible with [skills.sh](https://skills.sh).

Each skill lives in its own folder under `skills/` with a `SKILL.md` file that coding agents load on demand.

## Install skills

Install skills using the `skills` CLI:

```bash
# Install all skills from this repository
npx skills add bdbch/skills-collection

# Install a single skill
npx skills add bdbch/skills-collection --skill data-driven-ui-states

# List available skills without installing
npx skills add bdbch/skills-collection --list
```

You can also pass the full GitHub URL instead of the shorthand:

```bash
npx skills add https://github.com/bdbch/skills-collection --skill data-driven-ui-states
```

## Available skills

| Skill | Description | Source |
| --- | --- | --- |
| [`data-driven-ui-states`](./skills/data-driven-ui-states/SKILL.md) | Design and implement data-driven UI screens with five states: loading, empty, error, overflow, and loaded. | Video: "The UI Screens You Forgot to Design" (0:00-7:57) |

## Repository structure

```text
skills-collection/
├── README.md
└── skills/
    └── data-driven-ui-states/
        └── SKILL.md
```

## Add a new skill

1. Create a directory under `skills/<skill-name>/`.
2. Add a `SKILL.md` file with YAML frontmatter containing at least `name` (matching the directory name) and `description`.
3. Add a row for the new skill to the table in this `README.md`, including any external source reference.
