# The audit

Read-only. Its output is a document the user approves before anything moves.

## 1. The inventory script

Write it into the repo's own scripts folder (it is reused by the enforcement phase), with a test
that runs it against a small fixture and against the repo itself. It walks the documentation,
scripts, workflows, configuration, guide files, and any out-of-repo notes folder the user names,
and writes one CSV row per file:

| column | how |
|---|---|
| path | repo-relative |
| bytes, lines | `wc -c`, `wc -l` or the language's equivalent |
| last change | `git log -1 --format=%cs -- <path>` |
| citations | `git grep -l <basename>` count over tracked files, excluding itself |
| read by a test | `grep -l <path>` under the test folders |
| kind | guide, decision, rulebook, plan, spec, status, script, workflow, config, research, verification, other (by folder and name pattern, printed so the user can correct it) |

Then prints totals by folder and by kind. Count, never read: 1,000 files is a minute of script
time and an afternoon of reading.

Per-stack extras: Rust: `cargo metadata` for the crate graph, `cargo tree --duplicates`; Node:
`pnpm ls --depth 0`, `pnpm outdated`; Swift/Android: the package manifests and lockfiles' ages.

## 2. The current-state table

One row per concern; the standard column is the target, the measured column is from the script.

| concern | measured (the command) | the standard |
|---|---|---|
| Guide file for assistants/contributors | lines | under about 150 lines, mostly pointers to one owner per fact |
| Decisions (ADRs) | count, total size, status spellings | one page each, an index, three statuses, superseded ones marked |
| Rulebooks / long reference docs | each file's size | each rule a check or a one-line reference; the document short |
| Tracking | open items, closed items, where, last drift found | issues, a milestone per version, one board; PRs close issues |
| Status files (handoff, "where are we") | count, size, how often rewritten | none: the board is the status |
| CI | workflows and whether enabled; custom runners/scripts | a required check on every PR, from one definition of the steps |
| Tests | count, time of a full run, flaky ones | a part check per change, the full suite at defined points |
| Release | how a version is built and signed; manual steps | one command or workflow, tags, generated changelog |
| Backups | what exists only on this machine; last backup; last restore | copied off-machine nightly, deletion-safe, restore proven |
| Secrets | where; ever in git (`git log -p -S` on likely names) | never in git; an example file; a scanner in CI |
| Dependencies | pinned? audited? last update | lockfile committed, audit in CI, a bot for updates |
| Docs as a whole | file count, size, by folder | live docs indexed; history under an archive with a README |

## 3. The verdicts

One row per file or file family, one verdict each, with the reason in a clause:

- **keep**: short, true, read. Name who reads it and when.
- **merge into `<file>`**: the fact has two homes; this one becomes a pointer or disappears into
  the other.
- **becomes a check `<name>`**: the rule the file states, and the lint, test or CI step that will
  hold it. The file stays until the check lands, then shrinks to one line naming the check.
- **archive**: history that tracked things cite. `git mv` under `docs/archive/<year>/`, never
  edited again; the archive's README names it and why.
- **retire**: nothing cites it, or what cites it is itself retired. Deleted by `git rm` in a
  commit that lists it.

A verdict never argues from a name. "Looks old" is not a reason; "last changed 14 months ago,
cited by nothing, its subject superseded by ADR-0123" is. Rows you cannot settle go to the user
as one grouped list with your recommendation first.

## 4. The standard, as measurable lines

One page, `docs/standards.md`. Each line is something a test can read:

```
- The assistant guide is under 150 lines.
- Every decision file carries one of: Accepted, Superseded by <N>, Proposed; the index lists it.
- No reference document in the live docs is over 60 KB.
- Every open piece of work is an issue; no status file lists work.
- Every pull request to main has the CI check required and passing.
- The CI steps have one definition that both local runs and the workflow call.
- The off-machine copy of each irreplaceable folder is under 2 days old.
- A restore of the copy has been proven within the last 6 months (a dated record).
- No secret pattern appears in the repository's history after <date of the sweep>.
- The lockfile is committed and the audit step is in CI.
- Every live document is reachable from the docs index; every archived one from its archive README.
```

The enforcement phase writes one test per line. Lines the user wants different are changed here,
with the date, not argued with in the test.

## If no spec exists yet (Phase 3 fallback template)

```markdown
# <Name>: the spec (reconciled <YYYY-MM-DD>)
## What it is   ## Who uses it   ## What has shipped   ## Version in flight does
## Not yet   ## Done looks like   ## Where built and intent disagree   ## Open questions
```
