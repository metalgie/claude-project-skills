# The migration plan

A file in the repo, written for a session that has none of this conversation. Its header gives
the why (the user's words), the before table, what the plan never touches, when each phase may
start, the three estimates, and how a part is worked and recorded. Then the phases, each a
top-level checkbox per part.

## A part's shape

```
- [ ] **Part Na: <what it does, in a line>.** <The steps, with the commands or the files.>
  <What it replaces, by name.> <His/her picks, if any.> Done when: <a measurable proof: a
  command's output, a red-then-green run, a screenshot of the board>.
```

Two to three hours of work. Ends committed, its line ticked, its commit message the story. A
part that touches a script or any file operation gets a test that failed before the change and a
code review at the level sensitivity and size set (working-rules.md rule 3: sensitive code
high/max/max, ordinary code medium/high/max for a small/medium/large diff, size from
`git diff --stat`; a fix round one level below, never under medium; none for Markdown only; two
fix rounds at most, then stop and tell the owner).

Every part after Part 0 runs in its own session, started by the coordinator with the brief
working-rules.md section 1 describes. The plan's header says so in one line, and each part's
line is written so that it can be pasted as that brief's core. When a part session ends, the
coordinator reads its commit and diff and tells the owner, in the same turn, what the part did,
its hash, the review's findings, what is left, and which part is next; it never goes quiet after
a part finishes (working-rules.md section 1). Write that sentence into the plan's "How a part is
worked" too, so a coordinator that starts from the plan alone knows it.

## Phase templates

### Part 0: the rules in the folder (always first, may run in the coordinator's session)

- `CLAUDE.md` under 150 lines: who the owner is and how to explain to them; read-first pointers
  (spec, plan, standard, contributing); the commands exactly as the check runs them; the no-go
  list as one line each; the working rules as one line each with a pointer to CONTRIBUTING.md.
- `CONTRIBUTING.md`: the part loop; the review table (sensitivity by size) with the project's
  thresholds and date; the security review's cadence for this project; the loop guard and the
  review ceiling; tests red first; the commit format and sign-off.
- Where the host supports hooks (Claude Code: `.claude/settings.json`), a post-commit reminder
  that names the review rule, and a stop guard for autopilot. Both are small scripts in the
  repo's scripts folder, each with a test.
- The audit documents, the standard, the spec, the first ADR and this plan, committed together.
  Done when: a fresh session opened in the folder can state the rules without being told them.

### Safety first

- Backups: an off-machine copy of every folder that exists only on this machine. **Additive** for
  anything irreplaceable (a deletion at the source must not reach the copy within a day; most
  real losses are deletions, not dead drives), a mirror only where the source rotates its own
  files. A marker file in the destination the script refuses to write without (a mirror into the
  wrong folder empties it). A scheduled run; the user registers it (a standing change to their
  machine is theirs). A restore proven once and dated. An age guard that fails a check when the
  copy is older than N days and says so when the destination is unreachable (never silently
  green).
- Branch protection: pull requests only, a required check, no force push. Try a direct push and
  see it refused.
- Secrets sweep: `git log -p -S` for the likely names; anything found is rotated by the user and
  the history rewritten only by their decision.

### Tracking

- Labels (kind, priority), a milestone per planned version, one board with Next / In progress /
  Review / Done and auto-add.
- A migration script, tested on a fixture: open items to issues with the original text verbatim
  and a footer naming the source heading and commit; a dry run the user reads row by row (say up
  front how long that reading takes). Closed items frozen where they are, each still citable;
  optionally imported as closed issues for one search box.
- Status files retire to two lines pointing at the board. Scripts that read them are re-aimed at
  the board or retired with their tests. Every text that described the old way is amended in the
  same commit.

### CI

- The existing check script becomes the one definition; the workflow calls it on self-hosted or
  hosted runners. Seen RED once on a deliberate error (the run's URL in the commit), then green.
- Required on the default branch. Then a **soak**: the old and the new both run on every merge for
  two weeks; every difference in verdict is an issue filed that day. Only then does the old
  orchestration retire, its tests deleted with it (never re-aimed), its docs archived, its ADRs
  marked superseded.

### Docs diet

- The guide file to under about 150 lines: who the user is; read-first pointers; the commands
  exactly as CI runs them; the non-negotiables, one line each, pointing at the check that holds
  it. Each cut paragraph is already a check (named) or moves to its one owner (named).
- Process documents to one CONTRIBUTING page: the loop, the review rule, what is worth fixing,
  one home per fact, the commit format.
- Rulebooks one at a time, smallest first: each rule sorted into already-a-check (a one-line
  reference) / becomes-a-check (an issue each, the rule stays until the check lands) / judgement
  kept in a sentence / history archived. Done when the file is under the standard's size and every
  former rule is accounted for in the commit message.
- Decisions: a script normalises statuses and writes the index; the user marks superseded ones
  from a proposed list; a test keeps the index current.
- Notes or memory outside the repo: consolidated, duplicates merged, stale facts fixed or deleted
  (each deletion listed), under git.
- The docs folder: an archive per year with a README; a top-level docs index; a link check added
  to the part check so no move broke a reference.

### Enforcement

- One test per line of the standard, red first on at least one line (quote it), then the line
  fixed or the standard amended by the user's word. The inventory script reused for the counts.
- The close: the before/after table, the plan ticked with proofs, the hand steps left to the user
  (only those working-rules.md's rule 1 reserves for the owner: a secret, money, visibility or
  billing, another machine, deleting data, a product pick; everything else a session did itself),
  the memory or guide updated, the clear-up.

## Rollback

Every phase is one pull request on a branch; nothing is deleted, so a rollback is a revert of
that PR plus, for tracking, closing the issues the script created (it writes their numbers to a
file for exactly this). For CI, the soak means the old path is still there until it is retired
on purpose.
