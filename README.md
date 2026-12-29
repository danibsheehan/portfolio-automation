# portfolio-automation

Claude Code skills that power scheduled cloud routines keeping
[`danibsheehan.github.io`](https://github.com/danibsheehan/danibsheehan.github.io) current: one
reads Danielle's portfolio-linked project repos every week and drafts a short people-friendly
summary of what changed in each; a second, monthly routine re-reads those same repos' actual
current state and corrects any Pitch / Stack / "Automation and AI" copy that's quietly gone stale
since it was written; a third checks in with her each month about career updates, agrees the
wording with her in chat, and updates her About page; a fourth, also monthly,
re-reads two further infrastructure repos (`dani-foundations`, `dani-actions`) plus this repo's
own skills and corrects the Systems page wherever it's drifted from what those repos actually do;
a fifth, weekly, refreshes the data behind the Systems page's "recent activity" snapshot with each
routine's most recent PRs. All five open a PR (never merge it) against `danibsheehan.github.io` to
make the change.

This repo holds no application code of its own — it exists so these skills have exactly one home
instead of a duplicated copy inside each project repo they cover (see "Why a separate repo"
below).

## Skills

### weekly-project-update

[`.claude/skills/weekly-project-update/SKILL.md`](.claude/skills/weekly-project-update/SKILL.md)
documents, in order: how to gather a repo's past week of changes, how to filter for
people-relevant signal (skipping routine dependency bumps and doc-only churn), the voice the
blurb should be written in (warm, punchy, human, dual-audience), when the portfolio page's Pitch
or Stack card text also needs a rewrite, how to edit/PR the portfolio repo — one PR per source
repo with real signal, never merged automatically — and a staleness fallback that refreshes the
"Recent updates" byline (without inventing news) once a repo's block has gone several weeks
without a real update.

The same file also documents a second, independent routine on its own monthly cadence — a
**monthly accuracy audit** (see the skill's "Monthly accuracy audit" section). Where the weekly
steps above can only catch drift that shows up in that week's diff, this pass re-reads each
repo's actual current state (README/AGENTS.md, CI/workflow config, autonomy-related skills) and
corrects any Pitch / Stack / "Automation and AI" claim that's quietly gone stale — including slow,
cumulative drift no single week's diff would have caught. Same one-repo-one-PR, never-merge
discipline as the weekly routine; a quiet audit (nothing drifted) opens no PR.

**Repos currently covered** (same table drives both the weekly summary and the monthly audit):

- [`danibsheehan/caught-looking`](https://github.com/danibsheehan/caught-looking)
- [`danibsheehan/musing`](https://github.com/danibsheehan/musing)
- [`danibsheehan/baseball-collection`](https://github.com/danibsheehan/baseball-collection)
- [`danibsheehan/gotta-catch-em-all`](https://github.com/danibsheehan/gotta-catch-em-all)

See the skill's "Adding a new repo to coverage" section for how to extend this list.

### work-experience-update

[`.claude/skills/work-experience-update/SKILL.md`](.claude/skills/work-experience-update/SKILL.md)
checks in with Danielle about career updates — a new role or promotion, a win, a talk or published
post, a course or certification, a milestone in coaching her engineers — and agrees the exact
wording with her in chat. Once she approves it, it opens one PR against `danibsheehan.github.io`'s
`about/index.html` (distinct from `weekly-project-update`, which only touches
`projects/index.html`). Most updates go in the `#changelog` section, where each role is a card
grouped into Added/Changed/Fixed/Notes bullets; the page's intro and stats change only when an
update affects them. Items that can't be public yet are kept in a private log and raised again at
the next check-in. Scoped to her current role and any future one; past roles' cards are left alone.
It runs as a monthly check-in, and she can also start it any time she has something to report (see
"Autonomy boundary" below).

### systems-page-audit

[`.claude/skills/systems-page-audit/SKILL.md`](.claude/skills/systems-page-audit/SKILL.md) runs
monthly and keeps `danibsheehan.github.io`'s `systems/index.html` ("Systems & Automation" page)
accurate. That page describes three infrastructure repos, one panel each —
[`dani-foundations`](https://github.com/danibsheehan/dani-foundations) (a shared Claude Code
skills toolbox), [`dani-actions`](https://github.com/danibsheehan/dani-actions) (reusable GitHub
Actions workflows), and this repo itself — and each panel's counts, example-standard bullets, and
"why it matters" claims can quietly drift as those repos evolve. This skill re-reads each panel
against its actual source of truth (that repo's README/file counts, or — for its own panel — this
repo's current skill files) and opens a correction PR only where a specific claim has actually
gone stale, one PR per panel with drift; a quiet month opens nothing.

### automation-pulse-refresh

[`.claude/skills/automation-pulse-refresh/SKILL.md`](.claude/skills/automation-pulse-refresh/SKILL.md)
runs weekly and refreshes `danibsheehan.github.io`'s `assets/data/automation-pulse.json` — the
data file behind the Systems page's "recent activity" snapshot — with each routine's most recent
PRs against that site. Unlike every other skill here, it doesn't draft or correct portfolio prose
at all; it only reads `danibsheehan.github.io`'s own PR history (by branch-name convention) and
rebuilds structured PR metadata, no project-repo checkouts needed. Single PR per run.

## Autonomy boundary

**In plain English:** these routines may open PRs against `danibsheehan.github.io` on their own.
They never merge anything, and `weekly-project-update` never writes to any of the source repos it
reads from — those are read-only inputs. Opening a PR doesn't ship anything — a person still
reviews the diff before the merge button matters. Merging is where risk lives, and that stays a
manual, per-PR decision, always.

| Skill | Trigger | Writes to | Guardrail |
|---|---|---|---|
| `weekly-project-update` | Scheduled cloud routine ("Weekly portfolio update") runs every Monday, cloning this repo plus the four source repos and following the skill step by step | `danibsheehan.github.io`'s `projects/index.html` — only the section belonging to the source repo the update came from | Opens one PR per source repo with signal that week; never merges — a person reviews and merges by hand |
| `weekly-project-update` (monthly accuracy audit) | A separate scheduled cloud routine ("Monthly portfolio accuracy audit") runs monthly, cloning this repo plus the four source repos and following the same skill's "Monthly accuracy audit" section | `danibsheehan.github.io`'s `projects/index.html` — only the Pitch / Stack / "Automation and AI" copy for a repo where a claim has drifted from that repo's actual current state | Opens a correction PR only where something has actually drifted; a quiet audit opens nothing; never merges — a person reviews and merges by hand |
| `work-experience-update` | A scheduled routine ("Monthly portfolio work-experience checkin") asks Danielle what's new each month and waits for her reply; she can also start it herself whenever she has something to report | `danibsheehan.github.io`'s `about/index.html` — the current or a new role's card in the `#changelog` section, plus the intro and stats when an update affects them; never `projects/index.html`. Also a private career log in her Google Drive | Opens no PR until she approves the exact wording in chat, then one PR per check-in; never merges — a person reviews and merges by hand |
| `systems-page-audit` | A separate scheduled cloud routine ("Monthly systems-page audit") runs monthly, cloning this repo plus `dani-foundations` and `dani-actions` (all read-only) and following the skill step by step | `danibsheehan.github.io`'s `systems/index.html` — only the panel(s) where a claim has drifted from that panel's actual source of truth | Opens a correction PR only where something has actually drifted, one per panel; a quiet audit opens nothing; never merges — a person reviews and merges by hand |
| `automation-pulse-refresh` | A separate scheduled cloud routine ("Weekly automation-pulse refresh") runs weekly, cloning this repo plus `danibsheehan.github.io` (no project-repo checkouts needed) and following the skill step by step | `danibsheehan.github.io`'s `assets/data/automation-pulse.json` only — never any page's prose | Opens one PR per run with refreshed PR metadata; never merges — a person reviews and merges by hand |

## Why a separate repo

`weekly-project-update` is inherently cross-repo — it reads four different source repos and writes
to a fifth. That's different from a typical per-repo skill (like `dependabot-triage`, which each
project repo has its own independent copy of, since each instance only ever operates on the repo it
lives in). A cross-repo orchestrator like this one either needs one canonical home, or N copies that
must be kept in sync by hand every time the voice guidance or repo list changes. `work-experience-update`
and `systems-page-audit` don't each read as many source repos, but they share this home too, so
every skill that writes to `danibsheehan.github.io` — including `systems-page-audit`'s two further
read-only sources, `dani-foundations` and `dani-actions` — lives in one canonical place instead of
being split across repos. One home wins — this repo is that home, referenced (never duplicated)
from each source repo's own README/AGENTS.md.

## AI agent tooling

This repo is worked in with Claude Code. Conventions live in [AGENTS.md](AGENTS.md) /
[CLAUDE.md](CLAUDE.md). The skills that power the routines live in `.claude/skills/`; skills for
working on the repo itself come from the
[dani-foundations](https://github.com/danibsheehan/dani-foundations) marketplace's `foundations`
plugin (see `.claude/settings.json`), namespaced `foundations:*`.
