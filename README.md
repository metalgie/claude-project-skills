# Two project skills for Claude Code

Two skills that make Claude Code set a software project up the way a strong professional team
would, whether you write code yourself or not.

| Skill | Use it when | You type |
|---|---|---|
| **new-project** | you have an idea and an empty folder | `/new-project` |
| **standardize-project** | you have a project that grew messy | `/standardize-project` |

They are a pair. Both aim at the same finished shape; one starts there, the other gets an existing
project there without a rewrite.

## The problem they solve

Most projects go wrong in the same two ways:

- **At the start:** building before deciding, and adding the tooling "later". Later, nothing is
  tested, nothing is tracked, and nobody remembers why a choice was made.
- **After a year:** the project works, but it has grown a pile of documents, lists and rules kept
  by hand. Finding out where you are takes longer than the work.

These skills make Claude do the dull, important steps in order, ask you before each decision, and
prove each step worked before moving on.

## new-project

Type `/new-project` in an empty folder and describe your idea. Claude then works through these
phases, and tells you which one it is in:

1. **An interview**, one topic at a time. Nothing is built yet.
2. **A one-page spec** you approve: what it is, for whom, what version 1 does, what it does *not*
   do yet, and what "done" looks like.
3. **The foundations,** before the first feature: a private GitHub repository, pinned tool
   versions, a formatter and linter, a test runner, automatic checks on every change, dependency
   updates, and a safe place for secrets. Each one is shown working, and the checks are seen to
   fail once on purpose so you know they catch a mistake.
4. **The standard project files,** each short: README, an architecture map, a contributing guide,
   a security page, a licence, a decisions folder, a guide for Claude, and an issue board.
5. **A walking skeleton:** the thinnest version that runs end to end, so you know the pieces
   connect before any of them is deep.
6. **The first milestone:** version 1 turned into a list of small issues, in order.
7. **Your working rules,** written down: how big a piece of work is, when code is reviewed and how
   deeply, when a security review runs, what Claude may never do without asking.

It works for any kind of project. The built-in recipes cover Rust services and command-line tools,
iPhone and Mac apps, Android apps and websites.

### What it asks you

Questions come **one at a time**, in Claude Code's pick window: each has two to four suggested
answers, the recommended one first, and you can always type your own instead. You are never
handed a list of questions to answer together. "Don't know yet" is a valid answer and is written
down as an open question.

The interview covers eleven topics:

| Topic | Examples |
|---|---|
| The problem | What does it do, in one sentence a stranger would understand? What do people do today without it? |
| The people | Who uses it: you, a household, a team, the public? How technical are they? |
| Platforms | Where does it run: a server, a phone, a browser? Must it work offline? |
| Version 1 | What must version 1 do? What is explicitly *not* in it? What would make you say "it is done"? |
| Data | What does it store? How private is it? What happens if it is lost? |
| Integrations | Which outside services, devices or file formats must it talk to? |
| Money and licence | Free or paid? Open or private? Where will it be published? |
| Scale and life | How big could it get? A weekend, a year, indefinitely? |
| You | Which tools do you know? How much time a week? |
| Risks | What is the one thing you are least sure will work? Any deadline? |
| How we work | How long is a piece of work? Who merges? When do reviews run? What is off limits? |

### What you end up with

- A repository where every change is checked automatically before it is merged.
- A one-page spec, and a list of what is deliberately left for later.
- A running, tested first version, however small.
- Version 1 as a board of small issues, so "what is next" is never a question.
- Your rules written where Claude reads them at the start of every session.

## standardize-project

Type `/standardize-project` in a project that already exists. It never rewrites your product and
deletes nothing: whatever is retired is moved to an archive with a note saying what it was.

1. **An interview** about the project as it is today.
2. **An audit that only reads.** A script counts every document, script and check, with its size,
   age and what refers to it. You get a table of where the project stands against a written
   standard, and a verdict for each file: keep, merge, turn into an automatic check, or archive.
   Nothing changes until you have picked.
3. **The spec, reconciled:** what the project really does today against what it set out to do,
   with the gaps listed.
4. **A review of the tools, layer by layer:** keep, upgrade or replace, each with its cost.
   Replacing a language or framework is never done inside the cleanup; it is written up as a
   project of its own.
5. **A migration plan in phases,** safest first: backups and a proven restore, then tracking, then
   automatic checks, then the documents, then turning the rules into tests.
6. **The work itself,** one phase at a time, each reviewed, each ending with "before" and "after"
   numbers side by side.

### What it asks you

Asked the same way: one question at a time, with answers to pick from or your own.

| Topic | Examples |
|---|---|
| What it is now | What does it do today? Is that what it set out to do? What is in flight that must not be disturbed? |
| Who depends on it | Who uses it today? Is it running somewhere you cannot easily update? |
| What hurts | After a week away, how do you find out where you are? What was lost or forgotten in the past year? |
| Appetite | Documents only, or tooling too, or even the stack? How much time can this take? |
| What must not move | Which procedures work and are trusted? Which rules exist because something went wrong once? |
| Tracking today | Where is the list of work? Has it ever drifted from reality? |
| Checks today | What runs before a merge? Has anything shipped broken that a check could have caught? |
| Knowledge today | Where are decisions written? Is there a map of the system, and is it true? |
| Safety today | What exists only on this machine? Was a restore ever tried? |
| The stack | Which parts would you drop if it were free to do so? |
| How we work | The same working-rules questions as new-project. |

### What you end up with

- Numbers, not impressions: what the project had before, and what it has after.
- One place for each kind of fact: work in issues, decisions in short records, one map, one guide.
- Rules that used to live in long documents turned into checks a tool runs.
- Backups that have been restored once, so you know they work.
- A plan written as a file in the repository, which any later session can pick up.

## Install

You need [Claude Code](https://claude.com/claude-code), plus `git` and the GitHub command-line
tool `gh`, signed in. The skills tell you what else your kind of project needs and how to get it.

1. Download this repository (the green **Code** button, then **Download ZIP**), or clone it.
2. Copy the two folders inside `skills/` into the skills folder of your user account. Create the
   folder if it is not there.
   - Windows: `C:\Users\<your name>\.claude\skills\`
   - Mac or Linux: `~/.claude/skills/`
3. Start a new Claude Code session and type `/new-project` or `/standardize-project`.

Install both. `standardize-project` reads two files that live in `new-project`.

## Good to know

- **You stay in charge.** Claude recommends, shows the alternative, and waits for your pick.
- **They are opinionated.** The defaults are one owner's choices from real projects: for example
  how deeply a change is reviewed for its size and risk, or that a session never fixes the same
  failure a third time without asking. Each rule is offered in the interview and you can decline
  it. All of them are in one file, `skills/new-project/references/working-rules.md`, which you can
  edit.
- **They use other skills you may have.** Reviews are done with Claude Code's `code-review` and
  `security-review` skills. If you do not have one, the interview records that as your choice.
- **Part of the working rules assumes the Claude Code desktop app,** where one session can start
  another for each piece of work. In a terminal, Claude gives you the command and the brief to
  paste instead.
- **A cleanup of a large project takes days, not minutes.** The audit tells you the size, in
  hours, before anything is changed.

## Licence

MIT. See [LICENSE](LICENSE).
