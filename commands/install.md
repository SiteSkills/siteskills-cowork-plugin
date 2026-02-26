---
name: install
description: Install a navigation skill from the SiteSkills marketplace. Use when the user asks to install a SiteSkill or add browser navigation support for a specific website.
---

# SiteSkills — Install a Skill

## Usage

```
/siteskills:install <slug>
```

## Steps

1. Run `siteskills install <slug>` in the terminal
2. The CLI downloads the skill and installs it for all detected AI agent environments
3. The skill is immediately available in future sessions

## If the CLI is not installed

```bash
npm install -g siteskills
siteskills install <slug>
```

## Finding the right slug

Use `/siteskills:search <query>` first to find the correct slug, or browse https://siteskills.ai

## Examples

- `/siteskills:install github` — GitHub navigation skill
- `/siteskills:install caniuse` — Browser compat data (already bundled in this plugin)
- `/siteskills:install amazon-product-search` — Amazon product search skill

## What happens

Skills install to all detected platforms simultaneously:
- Claude Code: `~/.claude/skills/<slug>/SKILL.md`
- Cursor: `.cursor/rules/siteskill-<slug>.mdc`
- Windsurf, Cline, Roo Code, Continue, Copilot, Aider, OpenHands, Gemini CLI, Codex — all detected automatically
