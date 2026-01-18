# AI Skills

English | [简体中文](./README_ZH.md)

A collection of skill packages for AI development assistants, providing enhanced capabilities in specialized domains.

## Introduction

AI Skills is an open-source skill package repository designed to provide reusable professional skill definitions for AI programming assistants. Each Skill is an independent knowledge module containing best practices, standards, and workflows for specific domains.

## Features

- 📦 **Modular Design** - Each Skill is independently encapsulated and loaded on demand
- 🎯 **Professional Focus** - Deep optimization for specific tech stacks or domains
- 📝 **Standard Format** - Unified SKILL.md specification, easy to understand and extend
- 🔄 **Continuously Updated** - Tracking technology trends, keeping best practices current

## Available Skills

| Skill Name | Description |
|------------|-------------|
| [senior-frontend-engineer](./senior-frontend-engineer/) | High-aesthetic frontend development standards for 2026, covering Tailwind CSS, shadcn/ui, Framer Motion, etc. |

## Quick Start

### Usage

1. Browse the [Available Skills](#available-skills) list
2. Enter the corresponding skill directory and view `SKILL.md` for detailed specifications
3. Import the skill package into your AI programming assistant

### Directory Structure

```
skills/
├── README.md
├── README_ZH.md
├── LICENSE
├── CONTRIBUTING.md
├── SKILL_TEMPLATE.md          # Template for creating new skills
└── <skill-name>/
    ├── SKILL.md               # Skill definition file (required)
    └── <skill-name>.zip       # Package file (optional)
```

## Skill Format Specification

Each skill must contain a `SKILL.md` file in the following format:

```markdown
---
name: skill-name
description: Brief description of the skill
---

# Skill Title

Detailed skill description and usage guide...
```

For detailed specifications, please refer to [SKILL_TEMPLATE.md](./SKILL_TEMPLATE.md).

## Contributing

We welcome community contributions! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) to learn how to:

- Submit new skill packages
- Improve existing skills
- Report issues and suggestions

## License

This project is open-sourced under the [MIT License](./LICENSE).

## Links

- [GitHub Repository](https://github.com/ai-cashbox/skills)
- [Issue Tracker](https://github.com/ai-cashbox/skills/issues)
- [Changelog](./CHANGELOG.md)
