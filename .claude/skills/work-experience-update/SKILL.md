---
name: work-experience-update
description: >-
  Checks in with Danielle about career updates in her current role or a new
  one, never past roles: promotions, wins, talks, published posts, courses or
  certifications, coaching milestones. Drafts the wording with her in chat, and
  once she approves it opens (never merges) one PR against
  danibsheehan/danibsheehan.github.io updating about/index.html: the #changelog
  job cards, plus the intro and stats when an update affects them. Use for the
  monthly check-in, or any time Danielle shares a career update for her
  portfolio site.
---

# Work experience update (career check-in → portfolio)

`danibsheehan/danibsheehan.github.io` has an `about/index.html` with a `#changelog` section — a
changelog-styled `<ol class="experience-timeline" id="experience-story-rail-list">` of
`experience-timeline__item` entries, one per role, that goes stale as Danielle's career
progresses. Each entry is an `<details class="experience-card experience">`: a `<summary
class="experience__summary">` holding the logo, version, company, position, and dates, followed
by an `<div class="experience__description">` made of one or more `.changelog-group` blocks
(`changelog-label--added` / `changelog-label--changed` / `changelog-label--fixed` /
`changelog-label--notes`, each with a `<ul class="prose-list">` of bullets). This skill asks her
what's new, agrees the exact wording with her in chat, and then opens a PR. It never merges the PR
it opens — see this repo's [`README.md`](../../../README.md#autonomy-boundary) for the full
autonomy boundary this skill operates under.

This is a different target than [`weekly-project-update`](../weekly-project-update/SKILL.md),
which only touches `projects/index.html`. This skill only touches three parts of
`about/index.html`: the `#changelog` cards, the intro (`.page-intro__lede`) and the stats
(`#stats`). It never touches `projects/index.html`, `index.html` or anything else on the About
page.

## Scope filter

Cover career updates in Danielle's current role (the card whose dates say "present") or a new one:

- a new role or company, a promotion, or a change in title or team
- career wins and launches
- milestones in coaching her engineers
- talks and published blog posts
- courses and certifications

Past roles are finished: don't ask about them, suggest changes to them or edit their cards. If an
update is about a past role, say it's out of scope rather than drafting anything. The one exception
is closing out the current job's card when she moves to a new company (step 2).

Danielle's resume and LinkedIn are managed separately: never edit them or draft for them.

## Privacy

The site is public, and so are PRs' text and this repo. Keep these out of the site, the branch
name, the commits and the PR text unless they've been publicly announced:

- employee names
- unreleased products
- metrics
- clients

Team names and approximate team size are fine. Describe coaching milestones without details that
could identify someone, such as a person's title, start date or circumstances. If it isn't clear
whether something has been announced, ask Danielle.

## Order of work

### 1. Ask what's new

In the monthly check-in, post this checklist and wait for her reply. Don't read any repo, site or
document first: the run is unattended, and a permission prompt would hold up the questions.

1. Any change to your role, title or teams?
2. Any wins or launches?
3. Any milestones in coaching your engineers?
4. Any talks or published posts?
5. Any courses or certifications?
6. Anything else worth recording?

The scheduled task's prompt carries a copy of this checklist, so change both together. If Danielle
starts the skill herself with an update already in hand, skip the checklist and go to step 1a.

If she doesn't reply, do nothing.

### 1a. Follow up, once

After she replies, read the live state of `about/index.html` on `master` and the private career
log (see "Career log" below). Then send at most one round of follow-up questions, covering only:

- held items in the log: has any of them been publicly announced since?
- details the draft needs, such as the outcome, scope or date
- anything the Privacy section makes unclear
- a time-based stat that looks out of date, such as years in software

Work only from what she says; don't research beyond it. If she has nothing new, still ask about
any held items. If there are none, or none can be published, stop there with no draft and no PR.

### 2. Decide where each update goes

- **New role at a new company** → a new `<li class="experience-timeline__item" id="<company-
  slug>">` containing a new `experience-card`, inserted at the top of `#experience-story-rail-
  list`.
  Then close out the previous job's card: if its `experience__dates` still says "present", replace
  that with the end year, and remove the `open` attribute from its `<details>` so only the newest
  card starts expanded. Confirm the end year with Danielle if she hasn't given it, and leave the
  dates alone if she's staying in that job too.
- **Update to the current role** (promotion, expanded scope, win, coaching milestone) → update that
  card's `experience__position` if her title changed, and append a new
  `.changelog-group` to its `experience__description` (or new bullets to the single most-fitting
  existing group — judgment call based on what the update describes) rather than editing or
  replacing prior bullets. The card stays where it is; it does not move.
- **Talk, published post, course or certification** → a bullet under **Notes** on her current
  job's card. If it's independent of that job, the bullet says so, so it doesn't read as work done
  for that company.
- **Intro and stats** → change these only when an approved update makes them wrong or incomplete,
  or when she confirms that a time-based stat is out of date.

### 2a. New company logo

For a new company, don't block on this. Draft the full card immediately: omit the `img` tag (or
leave the `experience__logo experience__logo--<company-slug>` classes stubbed with no `src`) and
insert an HTML comment in its place, e.g. `<!-- TODO: add Cloudinary-hosted logo for <Company>
-->`, so it's a drop-in once supplied. Separately, nudge Danielle for a Cloudinary-hosted logo URL
(matching the existing `res.cloudinary.com` pattern used by the other cards) — mention it in the
same turn and in the PR description, but never let it block opening the PR.

### 2b. Version number

A new company's card gets the next `experience__version` up from whatever's currently highest on
the page (e.g. `v3.0.0` would be followed by `v4.0.0`). An update to the current role never
changes its version.

### 3. Draft the content

The intro is written in the first person; match its existing voice. Everything below is about the
job cards.

Third-person, terse, resume-bullet-fragment voice matching the existing cards' tone — no "I",
concrete outcomes, team sizes, named initiatives, past-tense verb leading each bullet (e.g.
"Directed a greenfield AI-powered product from architecture through launch in 6 months," "Grew a
full-stack team across React/TypeScript, Vue/TypeScript, Go, and AWS — two teams, 11 engineers in
total"). Warm but factual, not marketing copy.

Group bullets into `.changelog-group` blocks by judgment, not a fixed template — not every group
needs to be populated for a short update:

- **Added** (`changelog-label--added`) — new ownership, initiatives, or products started.
- **Changed** (`changelog-label--changed`) — scope, team, or role shifts.
- **Fixed** (`changelog-label--fixed`) — stabilization, process fixes, mentoring outcomes.
- **Notes** (`changelog-label--notes`, optional) — talks, posts, courses, certifications, press,
  external links.

Reuse the existing `experience-card` / `experience__company` / `experience__position` /
`experience__dates` / `experience__description` / `changelog-group` / `changelog-label` /
`prose-list` BEM class names exactly — check `assets/css/` for the existing styling before adding
anything new.

### 4. Placement

The `experience-story-rail-list` list (id on the `<ol class="experience-timeline">`) is
newest-first, expressed via descending `experience__version`. Always read the current roles, order
and versions from the page itself. A new role's card goes at the top of that list with the next
version up (see step 2b). An update to the current role edits that card's `<li
class="experience-timeline__item" id="<company-slug>">` in place; it does not move. Note the stable
`id` lives on that `<li>` wrapper, not on the `<details>` element inside it.

### 4a. Get approval in chat

Show Danielle the exact final wording and where each piece goes (which card and group, or the
intro or a stat, with the current text beside any text being replaced). Revise as many times as she
likes. Don't create a branch or open a PR until she approves the final wording. This applies to
updates she starts herself too. Approving the wording is not approval to merge.

### 5. Branch, edit, PR

First check for an open PR from an earlier check-in (branch prefix `docs/experience-update-`). If
there is one, ask Danielle whether to update it or open a new one.

Days may have passed since step 1a, so start from a fresh copy:

```bash
gh repo clone danibsheehan/danibsheehan.github.io "$(mktemp -d)/danibsheehan-site" -- --depth 1
```

If the approved wording no longer fits because the page has changed since, go back to step 4a.

Branch off `master` as `docs/experience-update-<company-slug>-<YYYY-MM>`. Keep the
`docs/experience-update-` prefix: `automation-pulse-refresh` finds these PRs by it. Make exactly
the approved edits in `about/index.html` and nothing else. Open one PR per check-in with
`gh pr create` (or the equivalent GitHub tools if `gh` is unavailable), with a why-first
description (what changed and why it's going on the site), noting if a logo TODO is still
outstanding.

### 6. Never merge

Same as every other skill in this repo: opening a PR doesn't ship anything, a person still
reviews the diff. **Do not merge or approve the PR.** That decision is always manual.

## Career log

A private Google Doc in Danielle's Drive titled "Career Log" keeps track of items between
check-ins. Never link to it or quote it in this repo, the site or a PR.

- Create it at the first check-in that has something to record. Search for the title first, so
  there's only ever one. Never share it.
- Add one entry per item, with the date, a short summary and a status: **published** (with the PR
  link), **held** (can't be public yet) or **skipped** (she chose not to publish it).
- Describe held items in general terms, with no names, clients or figures. The doc is in her
  personal Drive, not her employer's.
- When a held item is published or dropped, update its status instead of adding a second entry.
- Update the log after the PR is open, or straight away if there's no PR.
- If Drive isn't available, tell her and carry on. The log never blocks a PR.

## Anti-patterns

- Touching `projects/index.html` — that's `weekly-project-update`'s territory, not this skill's.
- Creating a branch or PR before Danielle approves the final wording.
- Publishing anything the Privacy section rules out, or guessing that it has been announced.
- Drafting or editing anything for a past role, or for her resume or LinkedIn.
- Fabricating or guessing a Cloudinary logo URL instead of leaving the TODO comment and asking.
- Blocking card drafting on the logo being supplied.
- Merging or approving the PR, or leaving it in a state that looks pre-approved.
- Inventing or embellishing accomplishments beyond what Danielle actually said.
- Reordering or editing any existing card beyond the approved wording and, for a new company, closing
  out the previous job's card (step 2).
- Mutating or replacing the current role's prior `changelog-group` bullets when it's really an
  *update* to that role — append a new group or new bullets instead (step 2).

## Reference

- Target: `about/index.html` in `danibsheehan/danibsheehan.github.io` — the
  `experience-story-rail-list` list of `experience-timeline__item` entries in `#changelog`, plus
  `.page-intro__lede` and `#stats`.
- Autonomy boundary: this repo's [`README.md`](../../../README.md#autonomy-boundary) — "opens,
  never merges" is the guardrail for this skill too.
