# Piperack Skills

This repository contains [AI agent skills](https://skills.sh) for working with [Piperack](https://github.com/carlos/piperack). These skills work with Gemini, Claude, Cursor, and other agents.

## Installation

You can install these skills using `npx skills`:

```bash
npx skills add pipe-rack/skills
```

This command will prompt you to select which skills to install from this repository.

## Available Skills

### `piperack-configure`

Helps you configure Piperack for a project by analyzing the directory structure and generating a `piperack.toml` file.

**Features:**
- Detects project type (Node.js, Rust, Docker, etc.)
- Identifies required processes
- Generates a valid `piperack.toml` configuration
- Provides best practice suggestions

## Contributing

To create a new skill in this repository:

1.  Create a new directory for your skill.
2.  Add a `SKILL.md` file with the skill definition.
3.  Add any assets or references in `assets/` and `references/` subdirectories.

See [skills.sh](https://skills.sh) for more details.