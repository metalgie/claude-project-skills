# How we work: the rules a project adopts at its start

The one home for these rules. `/new-project` reads it at Phase 7 and `/standardize-project` at its
Phase 7; each ASKS the user which rules apply to this project (the interview's topic 11 gathers
the answers), then writes the chosen ones into the project's `CONTRIBUTING.md` (the loop) and
`CLAUDE.md` (the non-negotiables), naming the user's installed skills by name. Nothing here is
applied silently: the user picks, the pick is recorded, and from then on it is the rule.

**Why these rules exist, in the user's words (2026-12-15):** "get the app as bug free as we can,
not waste time, not go in loops doing the same thing over and over again, and have it security
reviewed if it's going to be accessed online." Every rule below serves one of those four.

## 1. Parts and sessions (bug-free, no wasted time)

- Work goes in **parts of about two to three hours**, each a top-level checkbox in a plan file,
  each ending **recorded**: committed, its line ticked, its commit message the story. A part
  estimated past three hours is split before it starts, never discovered to be huge halfway.
- **A session per part.** The session that holds the plan (the coordinator) starts a fresh session
  for each part, one at a time in the same checkout, with a brief that needs none of the
  coordinator's conversation: the part's line, the files, what done looks like, which rules apply.
  The coordinator reads the part's commit and diff before the next part starts, and writes no
  part's code itself (a second pair of eyes on every part comes free).
- **How a part session is started, mechanically.** In Claude Code's desktop app the coordinator
  calls the start-session tool (`mcp__ccd_session__start_session`, initiation `user_asked`,
  context `fresh`, the same folder, effort by risk as below); in a terminal it tells the user the
  one command to open the session and the brief to paste. The brief holds, in this order: the
  repo path and branch; the part's line copied from the plan; the files it may touch and the ones
  it must not; the rules that apply, as a pointer to the project's `CLAUDE.md` and
  `CONTRIBUTING.md`; what done looks like, measurable; and "commit with sign-off, tick the plan's
  line, report the commit's hash". The coordinator never does the part itself "because it is
  small": a small part is a short session. The exception is the very first part of a cleanup or a
  new project, which writes `CLAUDE.md` and `CONTRIBUTING.md` so that every later session starts
  with the rules in its folder; that part may run in the coordinator's own session.
- **The coordinator reports back, every time** (the user's words, 2026-12-15: *"if the session
  you started finished properly, you need to tell me what happened here so we can start the next
  step"*). When a part session ends its turn, the coordinator is woken by the host; it then reads
  the part's commit and diff (a session's report is not proof), and in the SAME turn tells the
  user in plain words: what the part did, the commit's hash, what the review found and what was
  fixed, anything left or unverified, and which part runs next. Then it either starts the next
  part (autopilot) or ends on the question "start the next part?". A coordinator that goes quiet
  after a part finishes has broken the rule; the user should never have to open the part session
  to learn that it is done. If the part session stopped on a question instead, the coordinator
  answers it from the plan or relays it to the user in one line, naming the session.
- **A part's pull request is merged by a session, never by the user's click** (the user's picks,
  2026-12-15, after two parts stopped to wait for a merge button). The interview asks which of
  two ways the project takes: **automatic**, the part session merges its own PR once the
  coordinator has read the diff and the checks are green; or **on the owner's word**, the PR waits
  until the owner says "merge" in chat, and then the session merges it. In neither case is the
  owner told to click Merge themselves. Releases to users are always the owner's word.
- **What needs the owner, and what a session does itself** (the user's pick, 2026-12-15). A session
  does, and reports, every step that is local and reversible: installing a tool through the
  system's package manager (winget, brew, apt, pip), setting git's name and email from the GitHub
  account it is logged in to (`gh api user`), registering a scheduled task on this machine,
  merging a PR by the rule above. It stops for the owner only on: a password or secret, money, the
  repo's visibility or billing, a step on another machine, deleting data, and a product pick.
  Read-only calls to a live service, for a measurement or a check, need no ask; any write does.
- Two parts run at once only when they touch no file in common; then each gets its own worktree
  and branch, and the coordinator merges. Two writers never share a file.
- Effort and model by risk: a part that touches file operations, security, stored data, a
  protocol between programs, or money runs at high effort; the rest at medium.

## 2. Autopilot (no wasted time, no loops)

When the user says **autopilot**, the coordinator does not stop for approval:

- At every fork it picks the robust, standards-following option, records the choice and why (a
  line in the plan or an ADR), and goes on. It stops only for a genuine blocker: an irreversible,
  outward-facing, money-spending or destructive action, or product intent the spec, design and
  standards cannot settle.
- It **keeps driving the part sessions**: start the part, read its result and diff, review, start
  the next. It ends its turn only on a question to the user or on the words "Autopilot is done".
  A stop guard (a hook) may hold this rule where the host supports one.
- **The loop guard.** The same check failing the same way twice means: stop, read the whole error,
  change the approach or ask. Never a third identical attempt. A check that passed is not run
  again until something it reads has changed. Every attempt is written down (the plan's part
  line or the commit), so the next session does not repeat it.
- **The review ceiling.** Review, fix, review again is a loop too. A part gets its first review
  round and at most two fix rounds. If the second fix round's review still produces findings,
  the session stops and tells the user: what remains, why each fix did not settle it, and the
  options (accept as a known limit, redesign the part, split it). It never starts a third fix
  round on its own. The same ceiling holds in autopilot: it is one of the questions a turn may
  end on.
- Autopilot changes how much is asked, never whether the standards, the tests, the reviews or the
  security rules hold.

## 3. Code review, every change, at a level set by sensitivity and size (bug-free)

- Every finished part is reviewed with the user's **code-review skill** before the next part
  starts; the coordinator's own read may come too, never instead.
- **The level comes from two axes** (the user's rule, 2026-12-15): how sensitive the code is, and
  how big the change is.
  - *Sensitive*: the part touches file operations (anything that deletes, moves or overwrites),
    security, stored data, a protocol between programs, or money. *Ordinary*: everything else
    (UI, a pure function, tests, tooling that only reads).
  - *Size*, measured from the diff, never guessed: **small** is under 50 lines changed in one
    file; **large** is over 500 lines changed or more than 10 files; **medium** is the rest.
    `git diff --stat` gives both numbers.

  | | small | medium | large |
  |---|---|---|---|
  | sensitive | high | max | max |
  | ordinary | medium | high | max |

- A **fix round** runs one level below its part's first round, never below medium. A part whose
  commit changed only Markdown needs no round (a drift check and the guards look at it). The
  thresholds above are the user's picks of 2026-12-15; a project's `CONTRIBUTING.md` may set its
  own, with the date.
- **No agent fan-out by default** (the user's picks, 2026-12-15). At high and max the skill's
  angles, verifications and sweep run one by one in the session, never as agents, whatever the
  project's size; agents only when the user says yes for that round, or in ultracode. This is
  written into every project's `CLAUDE.md` because the code-review skill's own default is the
  opposite (six angles as agents at once), and a project without the line gets the fan-out.
- **When a review does run as agents, each agent's effort is set explicitly** (the Agent tool's
  `effort`; the user's pick, 2026-12-15), never left to the session's own:

  | agent | effort |
  |---|---|
  | the line-by-line angle, or a single reviewer over the whole change | `high`; `max` when the part is sensitive |
  | every other angle, the verifiers, the sweep, re-checks of fixes | `medium` |

  No agent runs above the review's own level. The level decides what a review covers; the effort
  decides how long each agent thinks. Why: measured on another project of the user's, an angle
  took about 14 minutes at max and 2 at medium, and a review whose agents all inherited max took
  2 to 5 hours. The time saved by this rule is an estimate until a review has run under it. It
  changes nothing for a review run one by one in the session, which has no agents to set.
- **Ultracode is never a default.** It is on only for a turn in which the user typed the word
  meaning it; it does not carry over from an earlier message, a quoted word or a question about
  it does not count, and a session unsure whether it is meant asks before fanning out. While it
  is on, agents and workflows may run; the moment the turn ends, the rule above stands again.
- The review ceiling (rule 2): a first round and at most two fix rounds, then stop and tell the
  user.
- Each finding is **fixed with a failing test of its own** or recorded as needing no change, with
  the reason. The plan's line and the commit message name the review and its findings.
- A **simplify** skill, where the user has one, runs on the part's diff after the review and
  before the commit, never on a Markdown-only change.

## 4. Security review, by exposure (bug-free, safe online)

- At the end of every part that touches an input from outside the program (network, file, user
  text), authentication, authorisation, stored data, secrets, a dependency, or a process the
  program starts: the user's **security-review skill** on the part's diff.
- Before every merge to the default branch: the security review on the whole branch **when the
  app listens on a network, is reachable online, or handles other people's data**. A single-user,
  offline tool runs it before each release instead (the user's pick, 2026-12-15); its parts still
  get their own review by the first bullet. The interview's "where it runs" answer decides which,
  and the rule written into CLAUDE.md says which was chosen.
- The posture itself (parameterised queries only, no shell strings, every outside path validated,
  pinned and audited dependencies, no secrets in git, least privilege, signed releases) is written
  in SECURITY.md and enforced by lints and tests, not by the review alone.

## 5. Tests (bug-free)

- A new behaviour gets a **new test that failed before the change**; the red output is quoted in
  the commit. An existing test is never re-aimed: if its meaning must change, it is deleted and a
  new one written.
- One **part check** per part (format, lints, the tests that can see the change), after the
  review's fixes; the full suite at a milestone's end and before a release.
- A fixture varies where production varies and is constant where production is constant; a
  needle a sibling message shares proves nothing (assert the exact line, not a shared word).
- Optional, the user's pick: a mutation or sabotage pass once at a module's end, proving each
  test can fail.

## 6. Records once (no wasted time)

- The plan's ticks and the commit messages are the record inside a work block. No status file is
  rewritten per part; the board's "In progress" column is where we are.
- A decision that is hard to undo gets an ADR the same day; a process decision amends every text
  that says otherwise in the same commit.
- Dates absolute, never "today". Every number from a command, quoted.

## 7. Which skills, bound to which moment

At Phase 7 the skill lists the skills the host offers in this session and asks the user to bind
them, writing the answers into CLAUDE.md as a table:

The defaults offered (the user's picks, 2026-12-15) are the first two rows; the others are
offered only if the user asks for them:

| moment | skill | level / scope |
|---|---|---|
| a part is finished | `code-review` (default) | by sensitivity and size (rule 3's table); angles one by one, no agents; fix rounds one level below; two fix rounds at most |
| a part touched an outside input, auth, storage, secrets, a dependency, a child process | `security-review` (default) | the part's diff |
| before a merge (online or shared data) or before a release (offline, single-user) | `security-review` (default) | the whole branch |
| after the review, before the commit | `simplify` (only if asked) | the part's diff |
| a pull request is opened | `ship` / `steward` (only if asked) | watch CI and comments; the merge follows rule 1's merge pick |
| a plan is written | the project's plan file, not a chat message | one part per checkbox |

A moment with no skill bound to it is written as "none, by the user's pick on <date>" so the gap
is a decision, not an omission.

## 8. Interview topic 11: how we work

Asked in both skills' interviews, after the project questions:

- How long should a part be before it is split? (default: two to three hours)
- Do you want a session per part, or one session for a whole feature? (default: a session per
  part; the coordinator reads each)
- Will you use autopilot? Then: what may it never do without you? (default: nothing irreversible,
  outward-facing, money-spending or destructive)
- Which review skills do you have installed, and should they run as rule 3 and rule 4 say?
  (defaults: code-review and security-review; simplify and ship only if asked)
- May a review's angles run as agents at once? (default: never without your yes, whatever the
  project's size; ultracode only for a turn in which you typed it)
- Who merges a part's pull request: the session, once the coordinator has read the diff and the
  checks are green, or the session on your word "merge"? (either way, never your click)
- Does the app listen on a network, go online, or hold others' data? (decides rule 4's cadence)
- Mutation or sabotage testing: yes, at a module's end, or no?
- Anything that must never be done in this project (a no-go list), from past losses?
