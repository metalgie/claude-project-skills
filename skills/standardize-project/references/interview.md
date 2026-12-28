# The interview, for a project that exists

One question at a time ("How to ask", below). Paraphrase each topic's answers back in a line.
"Don't know yet" is recorded, not skipped. Where the repo already answers a question (a README
states the purpose), say what it says and ask whether it is still true, instead of asking cold.

## How to ask

**One question at a time, in the host's question window** (in Claude Code, the AskUserQuestion
tool: the window with a few answers to pick from). Never two questions in one message, and never
a list of questions to answer together.

- Each question carries two to four suggested answers, the likeliest or the recommended one
  first, each with a line saying what picking it means. The window always lets the user type an
  answer of their own; say so the first time.
- A question with no sensible suggestions (the one-sentence description, a story behind a rule)
  is asked alone as plain text, with one example answer, and the session waits for the reply.
- "Don't know yet" is offered as an answer wherever it could be true.
- The questions under a topic are asked one after another. When the topic is finished, its
  answers are paraphrased back in one line before the next topic starts.
- Where the host has no question window, ask in plain text, still one question a message, with
  the suggested answers numbered so the user can reply with a number.

## 1. What it is now

- In one sentence, what does the project do today? Is that what it set out to do?
- What has shipped: versions, platforms, how it is installed by its users?
- What is in flight right now (a branch, a plan, a release) that must not be disturbed?

## 2. Who depends on it

- Who uses it today: you, a household, a team, strangers? How many, roughly?
- Is anyone running it in a place you cannot easily update (a server, a phone, a customer)?
- Does anyone else contribute or review?

## 3. What hurts

- When you come back to the project after a week, how do you find out where you are?
- Which documents do you actually read? Which do you avoid?
- What has been lost, broken or forgotten in the past year, and how was it found?
- Where do you spend time that feels like bookkeeping rather than building?

## 4. Appetite

- Documents and tracking only, or also tooling (CI, release), or even the stack?
- How much of your time can this take, per week, and over how long?
- Is there a date (a release, a launch) this must finish before, or must not disturb?

## 5. What must not move

- Procedures that work and are trusted (a deploy script, a test rig, a signing flow).
- Rules that exist because something went wrong once (ask for the story behind each).
- Anything with legal weight: licence, sign-offs, security promises made to users.

## 6. Tracking today

- Where is the list of work? How many items are open, how many closed, how old is the oldest?
- How is "done" recorded, and by whom? Has the list ever drifted from reality?
- Would you want strangers to be able to file a bug one day? (Decides issues vs a file.)

## 7. Checks today

- What runs before a merge, and where (a laptop, a CI service, your own machines)?
- Has anything ever shipped broken that a check could have caught? What check?
- How long does the full check take, and how often does it actually run?

## 8. Knowledge today

- Where are decisions written? How many? When did you last read one back?
- Is there a map of the system? Is it true?
- Is there a guide for an assistant or a new contributor? How long is it?

## 9. Safety today

- What exists only on this machine? When was it last backed up, and was a restore ever tried?
- Where are secrets kept? Has one ever been in git?
- Are dependencies pinned and audited? By what?

## 10. The stack

- Which parts of the stack do you like, and which would you drop if it were free to do so?
- Any part that blocks something you want (a platform, a store, a performance target)?
- Any part you chose because it was the only one you knew at the time?

## 11. How we work

The questions are in `/new-project`'s `references/working-rules.md`, section 8, asked against
what the project does today: how long a part is before it is split; a session per part or not;
autopilot and what it may never do; which installed review skills run at which moment and at
what level; whether a part's merge is automatic or waits for the owner's word (a session merges
either way, the owner never clicks); whether the app is online or holds others' data (the
security review's cadence);
mutation testing; the no-go list, with the story behind each entry. Where the project already has
such a rule (a guide file says so), read it back and ask whether it stays.

## Closing

Read back the picture in ten lines: what it is, who depends on it, what hurts most, the appetite,
the no-go zones. Ask what you got wrong. Then measure (Phase 2) before proposing anything.
