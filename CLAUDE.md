# CLAUDE.md

@AGENTS.md

The above is the canonical, tool-agnostic reference. Everything below is Claude Code–specific
session mechanics.

## Skills

`.claude/skills` is the canonical skills directory — add new repo-specific skills here. Claude Code
auto-discovers and invokes them by task.

This repo also installs the `foundations` plugin from the `dani-foundations` marketplace (see
`.claude/settings.json`). See AGENTS.md's skill-trigger table for which of its skills apply here.
