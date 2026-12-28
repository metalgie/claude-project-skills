# docs/SPEC.md template

One page. Plain words. Every section present, even when its answer is "none" or "open". The spec
changes only by a pull request that says why, so the history of the spec is the history of the
product's intent.

```markdown
# <Name>: the spec

**Written:** <YYYY-MM-DD>. **Status:** draft | approved <YYYY-MM-DD>.

## What it is

<One or two sentences a stranger understands. What it does and for whom.>

## The problem it solves

<What people do today, and what hurts. Two or three sentences.>

## Who uses it

<The people, how technical they are, how many.>

## Where it runs

<Platforms, operating systems, online/offline, hosting.>

## Version 1 does

- <Each line one capability, in the user's words. Testable: a reader could check it.>
- ...

## Not yet (explicitly out of version 1)

- <Each line one thing people will ask for that is deliberately later.>
- ...

## Done looks like

<Two or three concrete sentences: "I can open the app on my phone, add a file, and see it
processed within a minute." These become the acceptance tests of the version 1 milestone.>

## Data

<What is stored, where, how private, what leaves the machine, how it is backed up and restored.>

## Integrations

<Outside services, APIs, devices, formats; which need keys or accounts.>

## Money, licence, publishing

<Free/paid, open/private, licence, where it ships, what stays private.>

## Risks, in order

1. <The least certain thing. The walking skeleton proves this first.>
2. ...

## Open questions

- <Everything answered "don't know yet", with who decides and by when if known.>
```

## After the spec

Each capability in "Version 1 does" becomes an issue in the version 1 milestone. Each big feature
later gets its own short design doc (`docs/design/<date>-<slug>.md`: the approach, where each
piece goes, what changes, how it is tested) before it is built. Small fixes get an issue only.
