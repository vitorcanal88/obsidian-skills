# CLAUDE.md

This file provides guidance for AI assistants working with the `obsidian-skills` repository.

## Project Overview

This is a documentation-only **Agent Skills library** for Obsidian automation. It contains no application code, build system, or test suite. All content is structured Markdown documentation following the [Agent Skills specification](https://agentskills.io/specification), making the skills compatible with Claude Code, Codex CLI, OpenCode, and other Agent Skills-compatible platforms.

**Author:** Steph Ango (kepano)  
**License:** MIT  
**Plugin version:** 1.0.1 (tracked in `.claude-plugin/plugin.json`)

## Repository Structure

```
obsidian-skills/
├── .claude-plugin/
│   ├── plugin.json          # Plugin metadata (name, version, author, keywords)
│   └── marketplace.json     # Marketplace listing config
├── skills/
│   ├── obsidian-markdown/   # Obsidian Flavored Markdown (.md files)
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── PROPERTIES.md
│   │       ├── CALLOUTS.md
│   │       └── EMBEDS.md
│   ├── obsidian-bases/      # Obsidian Bases database views (.base files)
│   │   ├── SKILL.md
│   │   └── references/
│   │       └── FUNCTIONS_REFERENCE.md
│   ├── json-canvas/         # JSON Canvas visual diagrams (.canvas files)
│   │   ├── SKILL.md
│   │   └── references/
│   │       └── EXAMPLES.md
│   ├── obsidian-cli/        # Obsidian CLI vault interaction
│   │   └── SKILL.md
│   └── defuddle/            # Web content extraction
│       └── SKILL.md
├── README.md
└── LICENSE
```

## Skills Summary

| Skill | File type | Description |
|-------|-----------|-------------|
| `obsidian-markdown` | `.md` | Obsidian Flavored Markdown with wikilinks, embeds, callouts, properties, LaTeX, Mermaid |
| `obsidian-bases` | `.base` | YAML-based database views with table/cards/list/map views, filters, formulas, summaries |
| `json-canvas` | `.canvas` | JSON Canvas v1.0 spec: nodes, edges, groups, layout |
| `obsidian-cli` | — | Obsidian CLI commands for vault and plugin/theme development |
| `defuddle` | — | Defuddle CLI for extracting clean Markdown from web pages |

## File Conventions

### SKILL.md Format

Every skill entry point is named `SKILL.md` (uppercase) and begins with a YAML frontmatter block:

```yaml
---
name: skill-name
description: One-line description with trigger phrases mentioning when to use the skill.
---
```

The description is important — agent platforms use it to decide which skill to load.

### Naming conventions

- Skill folder names: `kebab-case`
- All documentation files: `UPPERCASE.md` (SKILL.md, README.md, PROPERTIES.md, etc.)
- Reference documents live in a `references/` subdirectory within the skill folder
- No code files, no `index.js`, no `package.json` — this is a pure documentation repo

### Content structure within SKILL.md

1. Frontmatter (`name`, `description`)
2. H1 title
3. Workflow section (numbered steps for common usage)
4. Syntax reference sections with code blocks tagged by language (`yaml`, `json`, `markdown`, `bash`)
5. Complete example demonstrating the skill
6. References section linking to official external documentation

## Development Workflow

### No build step

There is no build process, compilation, linting, or test suite. Changes are live as soon as files are saved.

### Versioning

When incrementing the plugin version, update `.claude-plugin/plugin.json`:

```json
{
  "version": "1.0.1"
}
```

### Commit message style

The project uses **Conventional Commits** prefixes. Follow these patterns:

```
feat: add new skill or major feature
fix: correct factual or syntax errors in documentation
docs(<skill-name>): improve or expand skill documentation
chore: update plugin metadata, version bumps
```

Examples from history:
- `feat: improve skill quality scores across 4 skills`
- `docs(obsidian-bases): add Duration type documentation`
- `fix: obsidian-bases-duration-docs`
- `chore: update plugin version so it can be updated from the marketplace`

### Branch naming

Feature branches use the pattern: `claude/<description>-<hash>` or `improve/<description>`.

### Pull request workflow

Community contributions come in as PRs targeting `main`. PRs are merged with standard merge commits. The PR title often mirrors the conventional commit message.

## What to Do When Contributing

### Adding a new skill

1. Create `skills/<skill-name>/SKILL.md` with the required frontmatter (`name`, `description`)
2. Add detailed workflow steps, complete syntax reference, and a worked example
3. Create `skills/<skill-name>/references/` if supplementary reference docs are needed
4. Add the skill to the table in `README.md`
5. Bump the version in `.claude-plugin/plugin.json` if this is a significant addition

### Improving an existing skill

- Edit only the relevant `SKILL.md` or reference file
- Preserve the existing section structure and heading hierarchy
- Add examples rather than removing them — agents learn from examples
- Verify that code blocks have correct language tags and that YAML examples are valid

### Updating `.claude-plugin/plugin.json`

Only update `version` when publishing a new marketplace release. Do not modify `name`, `author`, `repository`, or `license` without explicit instructions.

## Key Content Rules

- **Wikilinks vs Markdown links:** Always use `[[wikilinks]]` for internal Obsidian vault notes and `[text](url)` for external URLs only. This distinction is critical to document accurately.
- **YAML in `.base` files:** YAML is strict — document quoting rules clearly. Strings with special characters (`:`, `#`, `{`, `}`) must be quoted.
- **JSON Canvas:** Must be valid JSON. Node and edge IDs must be unique strings. Always include `x`, `y`, `width`, `height` for nodes.
- **Code block language tags:** Use `yaml` for `.base` files and frontmatter, `json` for `.canvas` files, `markdown` for Obsidian Markdown examples, `bash` for CLI commands.

## What NOT to Do

- Do not add `package.json`, `tsconfig.json`, `.eslintrc`, or any tooling config — this is a documentation-only repo
- Do not create test files or CI workflows
- Do not rename files to lowercase — all documentation files are UPPERCASE by convention
- Do not add a `docs/` directory — supplementary content belongs in `references/` within the skill folder
- Do not modify `LICENSE` or `README.md` author attribution without explicit instructions
