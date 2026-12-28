# The interview

One question at a time ("How to ask", below). Paraphrase each topic's answers back in a line
before moving on. "Don't know yet" is a valid answer and is written into the spec as an open
question. Skip a question only when an earlier answer already settled it, and say so.

## How to ask

**One question at a time, in the host's question window** (in Claude Code, the AskUserQuestion
tool: the window with a few answers to pick from). Never two questions in one message, and never
a list of questions to answer together.

- Each question carries two to four suggested answers, the likeliest or the recommended one
  first, each with a line saying what picking it means. The window always lets the user type an
  answer of their own; say so the first time.
- A question with no sensible suggestions (the one-sentence description, a name, a story) is
  asked alone as plain text, with one example answer, and the session waits for the reply.
- "Don't know yet" is offered as an answer wherever it could be true.
- The questions under a topic are asked one after another. When the topic is finished, its
  answers are paraphrased back in one line before the next topic starts.
- Where the host has no question window, ask in plain text, still one question a message, with
  the suggested answers numbered so the user can reply with a number.

## 1. The problem

- What does the app do, in one sentence a stranger would understand?
- What do people do today without it, and what is painful about that?
- Why you, why now? (A hobby, a tool for yourself, a product, a portfolio piece.)

## 2. The people

- Who uses it? Just you, a household, a team, the public?
- How technical are they? Will they install things, edit config, read logs?
- How many at once, roughly: one, tens, thousands?

## 3. Platforms and shape

- Where does it run: a server you host, a phone, a browser, the command line, someone else's
  cloud? More than one?
- Does it have a user interface? Which kind: web page, native app, terminal?
- Does it need to work offline? On a slow network?
- Which operating systems must it support on day one?

## 4. Version 1 and not yet

- List what version 1 must do. Keep going until the list is complete; then cut it in half and
  ask which half is truly first.
- What is explicitly NOT in version 1? (This list protects the project more than the first.)
- What would make you say "version 1 is done"? Concrete: "I can do X from my phone and see Y."

## 5. Data

- What does it store? Files, a database, settings, nothing?
- How private is that data? Personal, financial, medical, someone else's?
- Does data leave the user's machine? To where?
- What happens if the data is lost? How would it be backed up and restored?

## 6. Integrations

- Which outside services, APIs, devices or file formats must it talk to?
- Any that need accounts, keys or paid plans?

## 7. Money, licence, publishing

- Free, paid, or undecided? Open source or private? Which licence, if open?
- Where will it be published: an app store, a website, a package registry, a download page?
- Any name, domain or branding already decided? Anything that must stay private (a real name)?

## 8. Scale and life

- How big could this get if it works? (Decides how much foundation is worth laying now.)
- How long do you expect to work on it: a weekend, a year, indefinitely?
- Will anyone else ever contribute?

## 9. You

- Which of the likely tools do you already know? Which would you like to learn?
- How much time per week? Working alone or with an AI pair?
- How do you like to track work: a board, a list, issues? (The skill recommends Issues plus a
  board; ask anyway.)

## 10. Risks

- What is the one thing you are least sure will work (a library, a device API, a performance
  target, an app-store rule)? That becomes the first thing the walking skeleton proves.
- Any deadline?

## 11. How we work

The questions are in `working-rules.md`, section 8: part length, a session per part, autopilot
and its limits, which installed review skills run when, whether a part's merge is automatic or
waits for the owner's word (a session merges either way), whether the app is online or holds
others' data (the security review's cadence), mutation testing, and the no-go list. Defaults are
offered; the user's answers are written into CONTRIBUTING.md and CLAUDE.md at Phase 7.

## Closing

Read back the whole picture in ten lines. Ask: "Anything I got wrong or missed?" Then write the
spec.
