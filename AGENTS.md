# AGENTS.md

Instructions for any coding agent (Cursor, Claude Code, or otherwise) working in this repo.
Human contributors: see [`README.md`](README.md) instead — this file is written for agents and
skips the narrative tour.

This repo holds no application code of its own. It's a set of Claude Code skills, most of them run
by scheduled cloud routines, that keep
[`danibsheehan.github.io`](https://github.com/danibsheehan/danibsheehan.github.io) current with
Danielle's project repos, infrastructure repos, and work experience.

## Autonomy boundary

These skills open PRs against `danibsheehan.github.io`; they never merge them, and never write to
any of the source repos they read from. Full boundary:
[`README.md`](README.md#autonomy-boundary) — do not restate or duplicate it here; that section is
the single source of truth.

## Skills

`.claude/skills/*/SKILL.md` are the canonical playbooks for the routines.

## Foundations plugin

This repo installs the `foundations` plugin from the
[`dani-foundations`](https://github.com/danibsheehan/dani-foundations) marketplace (see
`.claude/settings.json`). Its skills are namespaced `foundations:*`. The plugin also ships a
`PreToolUse` hook that blocks `git checkout -b` / `git switch -c` when the branch name doesn't
follow `foundations:branch-naming`.

## Skill triggers

Check this table when planning any change to this repo's own files (SKILL.md playbooks, README,
AGENTS.md/CLAUDE.md, settings), before finalizing a plan or checklist.

| Workflow point | Skill to invoke |
| --- | --- |
| Starting a task estimated to touch 3+ files or bundling multiple concerns, before editing | `foundations:pr-chunk-plan` |
| Executing a chunked task as a stack of small branches/PRs | `foundations:pr-stack-ship` |
| Naming a new branch | `foundations:branch-naming` |
| Writing or updating README, AGENTS.md, or CLAUDE.md | `foundations:doc-writer` |
| Final pre-PR checks | `foundations:pr-ready` |
| Drafting or updating a PR description | `foundations:pr-summary-draft` |

The plugin's other skills cover application code, CI, and deploys, which this repo doesn't have.

These skills govern work on this repo's own files only. They do not apply to the PRs this repo's
own skills open against `danibsheehan.github.io` — each of those skills fully specifies its own
branch/PR mechanics (see each skill's own file and the README's
[autonomy boundary](README.md#autonomy-boundary)). Their branch names still follow
`foundations:branch-naming`; each skill gives its exact prefix.

## Repos covered

See the `weekly-project-update` skill's own "Repos covered" table and "Adding a new repo to
coverage" section for the current list and how to extend it — not duplicated here.

## Constraints — do not

- **Commit or push directly to `main`.** Always branch first, following
  `foundations:branch-naming`'s `<type>/<slug>` convention, then open a PR — even for small or
  docs-only changes.
- **Commit secrets**, or amend/force-push/skip hooks (`--no-verify`) without being explicitly
  asked.
