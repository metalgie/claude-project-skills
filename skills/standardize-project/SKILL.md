---
name: standardize-project
description: Bring an EXISTING software project up to the structure a strong project has from day one, without a rewrite. Re-interviews its purpose, measures what grew (docs, tracking, checks, scripts, tooling), reconciles the spec with what was built, reviews the stack layer by layer (keep, upgrade or replace), and produces a phased migration plan with before/after numbers, then runs it part by part. Use when the user says "standardize", "clean up the project", "restructure", "upgrade the project", "bring it up to standard", or describes a project that "grew messy" or "wasn't built the way it should have been".
---

# Standardize an existing project

`/new-project` lays the foundation before the first feature. This skill is its pair: the same
target shape, reached from a project that already exists, has users or history, and cannot be
restarted. The one thing that distinguishes a good cleanup from a bad one is that the good one
**measures first, changes one thing at a time, and deletes nothing**: everything retired is
archived where it can be found, and every rule that survives becomes a check a tool runs.

Work through the phases in order and say which one you are in. The user decides every pick;
you measure, recommend and show the alternative.

**Audience.** The user may be new to coding. Explain *why* before *what*. Give every number its
source command. Give every estimate three ways: working hours, calendar time, and tokens (what
must be read whole, and what a script can count instead).

## Phase 0: before anything

1. Confirm the folder is the project's root (`git rev-parse --show-toplevel`) and read its
   `git status`. If another person or session has uncommitted work here, say so and touch only
   files that work does not; never stash or revert what you did not write.
2. Read the project's own guide first (`CLAUDE.md`, `README.md`, `CONTRIBUTING.md`, or whatever
   it has), then the first-level listing of every top folder. Do not read big documents whole
   yet; Phase 2 measures them first.
3. Say the plan in four lines: interview, audit, target, migration in phases. Say what this
   skill never does: it does not rewrite product code, and it does not change the stack inside
   this plan (Phase 4 may propose that as a project of its own).

## Phase 1: the interview

Read `references/interview.md`. Ask **one question at a time, in the host's question window**,
each with two to four suggested answers and room for the user's own ("How to ask" in that file);
paraphrase each topic's answers back. Every later pick in this skill is asked the same way, a
grouped pick-list being one window for each group. The questions
differ from a new project's: what the project IS today versus what it set out to be; who depends
on it right now; what hurts; how much change the user has appetite for (documents only, tooling,
or the stack); what must not move (a release date, users in the field, a procedure that works).
The interview ends when every topic has an answer or a recorded "don't know yet".

## Phase 2: the audit (read-only)

Read `references/audit.md`. Measure before deciding:

1. **Inventory by script**, never by reading: every document, script, workflow, config and guard
   with its size, lines, last change and how many tracked files cite it. The script stays in the
   repo (the enforcement phase reuses it).
2. **The current-state table**: one row per concern (guide file, decisions, rulebooks, tracking,
   CI, tests, release, backups, secrets, dependencies, docs as a whole), with the measured number
   and the standard beside it. This table is the plan's "before".
3. **Verdicts**, one per file or family: keep / merge into X / becomes a check (named) / archive /
   retire. A verdict never argues from a name alone. Rows you cannot settle go to the user as one
   grouped pick-list.
4. **The standard, written**: one page of measurable lines ("the guide is under 150 lines";
   "every open piece of work is an issue"; "every PR has a passing required check"; "the backup is
   under 2 days old"). The last phase turns these into a test.

Write the audit to `docs/<audit file>` and stop for the user's picks before anything changes.

## Phase 3: the spec, reconciled

Read `/new-project`'s `references/spec-template.md` if it is installed; otherwise the template in
`references/audit.md`. Write or refresh `docs/SPEC.md` from what the project actually does today
plus the interview: what it is, for whom, what is shipped, what is "not yet", what "done" looks
like for the version in flight. Where the built thing and the stated intent disagree, list the
gap; do not resolve it silently. Approved before Phase 4.

## Phase 4: the stack, layer by layer

Read `references/stack-review.md`. For each layer (language and runtime, build, dependencies,
tests, lint and format, CI, tracking, docs, release and signing, hosting, backups, security
posture) write one line: what is used, what the standard is, and a verdict of **keep**, **upgrade
in place** (same tool, newer or better configured) or **replace** with the cost in the three
units. A **replace** of a language or framework is never done inside this plan: it gets an ADR
that states the case and becomes a project of its own, sized honestly (a rewrite is the most
common way a working project dies). Put the whole table to the user as one pick-list.

## Phase 5: the target

One ADR: the finished shape (the four homes: code; tracking; knowledge; rules as checks), what
each existing thing becomes by name (from the verdicts), what stays exactly as it is, and the
user's picks recorded as settled. Every later phase's ADR names what it supersedes.

## Phase 6: the migration plan

Read `references/migration.md`. Write the plan as a file in the repo, meant for a session that
has none of this conversation: phases in order of safety, each a top-level checkbox, each with
what it does, what it replaces, what the user must pick, "done when" with a measurable proof,
and when it may start. The order that keeps a live project safe:

1. **Safety first**: backups that survive a deletion (additive copies, or versioning) and a
   proven restore; branch protection. Nothing else is worth doing on an unbacked-up project.
2. **Tracking**: live work into issues, a milestone per version, one board; closed history frozen
   in place with a pointer, never converted for its own sake. Hand-maintained status files retire.
3. **CI**: the project's existing check script becomes the one definition the workflow runs; the
   workflow is seen red once on purpose; it runs beside whatever it replaces for a soak period
   (two weeks is normal) before the old thing retires.
4. **Docs diet**: the guide file to pointers; process documents to one CONTRIBUTING page; each
   rule in a rulebook sorted into already-a-check / becomes-a-check (an issue each) / judgement
   kept in a sentence / history archived; decisions indexed and superseded ones marked; memory or
   notes consolidated.
5. **Enforcement**: the standard's lines as tests, red first on at least one; the audit's
   inventory script reused; the close.

Each phase is one pull request. Nothing is deleted: `git mv` into an archive folder with a
README that says what is there and why. A test that guarded a retired thing is deleted with it,
never re-aimed. Estimates in the three units at the top of the plan.

## Phase 7: running it, by the working rules

Read `/new-project`'s `references/working-rules.md` (the one home for how we work: parts and
sessions, autopilot as a coordinator that keeps driving the part sessions, the review level by
risk, the security review by exposure, tests, records once, and the binding of the user's
installed skills to the moments they run). The interview's topic 11 gathered which rules this
project takes; the ones it had before are kept where they still hold.

**The rules land FIRST, not last.** The migration plan's Part 0 writes the project's `CLAUDE.md`
(under 150 lines: who the owner is, read-first pointers, the commands, the working rules each as
one line) and `CONTRIBUTING.md` (the loop, the review table, the no-go list), so that every part
session after it starts in a folder that carries the rules. Part 0 may run in the coordinator's
own session; every later part is its own session, started as working-rules.md section 1 says
(the start-session tool, a brief with the plan line, the files, the rules pointer and "done
when"). A coordinator that finds itself editing a part's files has broken the rule: stop, commit
nothing, start the session.

In short: every part that changes anything but documentation is reviewed with the code-review
skill before the next starts, at a level from two axes (working-rules.md rule 3): sensitive code
(file operations, security, stored data, a protocol, money) high/max/max and ordinary code
medium/high/max for a small/medium/large diff, size read from `git diff --stat`; a fix round one
level below, never under medium; Markdown only none; at most two fix rounds, then stop and tell
the user what remains. The security-review skill on every part that touches an outside input,
auth, storage, secrets, a dependency or a child process, and on the whole branch before a merge
when the app is online or holds others' data. A new script gets a test that FAILED before the
script existed. The same failure twice means stop and ask, never a third identical attempt. Each
phase ends with its ADR and the "after" numbers beside the "before". Give the user a grouped
pick-list with a picture per phase, never a question per item.

If `/new-project` is not installed, say so and ask the user for the file before running Phase 7.

## Phase 8: the close

The standard's lines as a test, green; the current-state table filled in with the "after" column;
the plan's checkboxes all ticked with their proofs; what the user must still do by hand (register
a scheduled task, add collaborators, approve a store listing); and the memory or guide updated with
what the project learned, in one line each.

## Rules that hold throughout

- Measure, never guess: a size, a count or a date comes from a command you ran, quoted.
- Change one thing at a time, behind a proof. A soak before a retirement.
- Delete nothing. Archive with a pointer; history stays in git.
- One home per fact. If two files say it, one of them becomes a pointer.
- A rule worth keeping is a check. A rule only in prose is a request.
- Standard tools over invented ones; an invented one retires only once the standard one has
  proven it does the same job here.
- The user's words today outrank a recorded decision; record the new one the same day.
- Do not rewrite the product. The code that works is the asset the cleanup protects.
