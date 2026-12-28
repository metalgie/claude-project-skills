# The project shell

The same files every time, each short, each saying what it is for in its first lines. Replace
`<...>`. Keep every one of these under a page; a document nobody reads whole is not read.

## README.md

```markdown
# <Name>

<One sentence: what it is, for whom.> See [docs/SPEC.md](docs/SPEC.md) for the full intent.

## Run it

<The two or three commands to run it locally. Nothing else.>

## Develop

See [CONTRIBUTING.md](CONTRIBUTING.md) for the loop, [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
for the map. Work is tracked in GitHub Issues and the project board; there is no other list.

## Secrets

Copy `.env.example` to `.env` and fill it. `.env` is never committed. <Where each key comes from.>

## Licence

<Name of the licence, or "Proprietary. All rights reserved.">
```

## docs/ARCHITECTURE.md

The one map. Rewritten, never appended. Headings: the pieces (one paragraph each), how a request
or a file moves through them, where data lives, what each piece may and may not do, where the
rules for it are written (a lint, a test, an ADR). Start it at the walking skeleton and keep it
true at every merge; a CI step can fail when a top-level folder appears that the map does not
name.

## CONTRIBUTING.md

```markdown
# Contributing

## The loop

1. Pick an issue from the board (Next column). If there is none, write the issue first.
2. Branch from `main`: `feat/<slug>`, `fix/<slug>`, `docs/<slug>`.
3. Write the failing test for the change, then the change, then make the test pass.
4. `<format> && <lint> && <test>` locally (the same commands CI runs).
5. Open a pull request whose description says what and why, and `Fixes #<issue>`.
6. CI must be green; a review happens on every PR; the session merges with squash (<automatic
   after the coordinator's read, or on the owner's word "merge": the interview's pick>); the
   branch is deleted. The owner is never told to click Merge.
7. A session does, and reports, every local and reversible step itself (a tool install through
   the package manager, git identity from the GitHub account, a scheduled task on this machine).
   It stops for the owner only on a password or secret, money, the repo's visibility or billing,
   a step on another machine, deleting data, or a product pick. Read-only calls to a live service
   need no ask; writes do.

## Rules

- Small PRs: a few hundred lines. Split anything larger.
- Every finished change is code-reviewed before the next starts, at a level set by sensitivity
  and size (working-rules.md, rule 3's table: sensitive code high/max/max, ordinary code
  medium/high/max for small/medium/large, size from `git diff --stat`); a fix round one level
  below, never under medium; none for a Markdown-only change; at most two fix rounds, then stop
  and tell the owner. Each finding gets a failing test or a written "no change needed, because".
- A review's angles run one by one in the session, never as agents without the owner's yes for
  that round; ultracode only for a turn in which the owner typed it, never a default.
  With that yes, each agent's effort is set explicitly: the line-by-line angle `high` (`max` when
  the part is sensitive), every other agent `medium` (working-rules.md, rule 3).
- Every rule worth keeping is a lint, a test or a CI step. A rule only written in a document
  is a request, not a rule.
- One home per fact: tracking in Issues, decisions in `docs/adr/`, the map in
  `docs/ARCHITECTURE.md`, how-to in README and this file, intent in `docs/SPEC.md`.
- Commit messages: Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`,
  `test:`), body says why. Signed off (`git commit -s`).
- Dates in docs absolute: `YYYY-MM-DD`.
- Security: no secrets in git; parameterised queries only; no shell strings; validate every
  path and input from outside; dependencies pinned and audited in CI.
```

## SECURITY.md

How to report a vulnerability (an email or a private advisory), what is in scope, how fast you
answer. Plus the project's own posture in five lines (the rules above).

## LICENSE

Ask. Private/proprietary: a short "All rights reserved" notice. Open: MIT or Apache-2.0 unless
the user has a reason; `gh repo create --license` can add it.

## CHANGELOG.md

Generated, not written by hand: release-plz (Rust), changesets (TypeScript), Fastlane changelog
lanes (mobile), or git-cliff for any repo. The file says at its top which tool writes it.

## docs/adr/

`docs/adr/0000-template.md`:

```markdown
# <Number>. <Title, a decision stated as a sentence>

**Date:** <YYYY-MM-DD>. **Status:** proposed | accepted | superseded by <N>.

## Context

<The situation and the forces, in a paragraph.>

## Decision

<What was decided, in a paragraph.>

## Consequences

<What becomes easier, what becomes harder, what must be revisited and when.>
```

ADR-0001 is always "the stack": what was picked at Phase 3 and why. Write an ADR only for a
decision that is hard to undo (a storage format, a protocol, a framework, a licence, a security
boundary). A choice a one-line code change could reverse gets a commit message, not an ADR.

## CLAUDE.md (under 100 lines)

```markdown
# <Name>: guide for Claude

<One sentence on what the project is.> The user <is new to coding / is a senior developer>:
<explain why before what, comment liberally / keep comments to intent>.

## Read first

- `docs/SPEC.md`: what we are building. `docs/ARCHITECTURE.md`: the map.
- GitHub Issues and the project board: what is next. There is no other list.
- `CONTRIBUTING.md`: the loop and the rules. `docs/adr/`: why things are the way they are.

## Commands

<format>, <lint>, <test>, <run>: one line each, exactly as CI runs them.

## Non-negotiable

<The security rules. Test first. Small PRs. Every finished change reviewed with the code-review
skill before the next starts. Dates absolute. Nothing is done without proof.>

## How we work

<The rules the user picked from working-rules.md, each one line: part length; a session per part;
autopilot and what it may never do; the review level by risk; when the security review runs
(online or shared data: every merge; offline single-user: each release); who merges a part's PR
(the session, automatic or on the owner's word; never the owner's click); what needs the owner
(a secret, money, visibility or billing, another machine, deleting data, a product pick) and
what the session does itself (installs, git identity, a scheduled task here, read-only calls);
the loop guard (the same failure twice: stop and ask); records once.>

| moment | skill | level / scope |
|---|---|---|
| <from working-rules.md section 7, with the skills this user has installed> | | |

## Where things go

<Build output, temp files, test fixtures, backups: one folder each, all ignored, all inside the
repo.>
```

## .github/

- `ISSUE_TEMPLATE/bug.yml` (what happened, what you expected, version, steps) and
  `feature.yml` (the problem, who has it, what done looks like). `config.yml` with
  `blank_issues_enabled: false`.
- `PULL_REQUEST_TEMPLATE.md`: What / Why / How tested / `Fixes #`.
- `dependabot.yml`: the stack's ecosystem(s) plus `github-actions`, weekly.
- `workflows/ci.yml`: see foundations.md.
- `CODEOWNERS` only when there is more than one person.

## GitHub side, by `gh`

```bash
# labels: kind and priority
for l in "bug:d73a4a" "feature:a2eeef" "docs:0075ca" "chore:cfd3d7" "security:b60205" \
         "P1:b60205" "P2:fbca04" "P3:c2e0c6"; do
  gh label create "${l%%:*}" --color "${l##*:}" --force
done
# one milestone for version 1
gh api -X POST repos/{owner}/{repo}/milestones -f title="v0.1 <name from spec>" -f description="docs/SPEC.md, Version 1 does"
# one project board (Projects v2): Next, In progress, Review, Done
gh project create --owner <owner> --title "<Name>"
# then add the Status field's options in the web UI (gh cannot yet), and the auto-add workflow
# so new issues land in Next.
```

Every issue: a title in the user's words, one kind label, one priority label, the milestone, and
a "done looks like" line in its body. The board's "In progress" column is where we are; nothing
else needs to say it.
