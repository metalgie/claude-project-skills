# The stack review

One line per layer. Three verdicts. The user picks from the whole table at once.

| layer | what to look at | keep when | upgrade in place when | replace when |
|---|---|---|---|---|
| Language and runtime | version pinned? supported? the team knows it? | current and known | pinned to an old but supported version | unsupported, or blocks a platform the spec needs |
| Build | one command builds everything? reproducible? | yes | several commands, or a hand step | the tool is abandoned or cannot target what the spec needs |
| Dependencies | lockfile, pins, audit, update bot | all four | missing one | a central dependency abandoned (its own ADR) |
| Tests | runner, time, flakes, what is not tested | fast, trusted | slow but trusted (parallel runner, split suites) | nobody trusts them (rebuild the net, not the product) |
| Lint and format | configured? run in CI? zero warnings? | yes | configured but advisory | none exists |
| CI | runs on every PR? required? one definition? minutes paid? | yes | self-built but trusted (wrap it in the standard runner) | nothing runs, or only on one person's machine |
| Tracking | issues? board? drift found? | issues and a board | issues without milestones or board | a file maintained by hand |
| Docs | guide length, map true, decisions indexed | short and true | long but true (diet) | wrong (rewrite the map from the code) |
| Release and signing | one command? signed? versioned artifacts? | yes | manual steps that work (script them) | artifacts unsigned or unversioned |
| Hosting / distribution | matches the spec's "where it runs"? | yes | same host, better configured | the host cannot do what the spec needs |
| Backups | off-machine? deletion-safe? restore proven? | all three | off-machine but a mirror (deletions propagate) | none |
| Security posture | written? enforced by checks? | both | written, not enforced | neither |

## The replace rule

A **replace** of the language, framework or storage is proposed only when the layer blocks
something the spec requires or is unsupported upstream, never because another tool is newer or
nicer. It is written as an ADR with: the blocking fact, the cost in the three units, what is
lost (every test, every fix the old code carries, the users' trust in a working thing), and a
strangler plan (the new piece beside the old, switched over one boundary at a time) rather than
a rewrite. It becomes a project of its own with its own plan; this cleanup does not contain it.

The rewrite trap, said plainly to the user: a working project's code holds hundreds of fixes
nobody remembers making. A rewrite drops them all and finds them again one at a time, in
production. The cleanup's job is to protect that code with structure around it, not to replace
it.

## Upgrade in place, worked examples

- A custom CI script trusted for a year → keep the script as the one definition of the steps; the
  standard workflow calls it; the custom orchestration around it (locks, notes, hooks) retires
  after a soak.
- A hand-maintained backlog with history → open rows become issues; closed rows frozen in place;
  the file becomes a pointer.
- A mirror backup → an additive copy (deletions stay), or versioning; a restore proven once.
- A 700-line assistant guide → 150 lines of pointers; each cut paragraph is already a check or
  moves to its one owner.
- ADRs with no index → a script writes the index and normalises the status line; process ADRs a
  later decision replaced are marked superseded, never deleted.
