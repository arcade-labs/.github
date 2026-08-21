# Contributing

These are the organization defaults. A repository may add to them; where a repository says
something different, that repository wins.

## Work starts as an issue

Every feature, and every bug somebody would notice, begins as a GitHub issue before it begins as
code. The pull request then closes that issue, so the work and the reason for it stay attached to
each other.

Typos, README lines and version bumps are exempt. When it is genuinely borderline, file it.

**An issue is read by people who were not in the conversation that produced it.** So:

- The title names the **surface** and either the **defect** or the **outcome**. A bug names what is
  broken, because the fix is implied and the defect is the thing to reproduce. A change names what
  it becomes, because nothing is broken to describe.
- The body carries **What**, **Why**, and **Done when**. The last one has to be falsifiable: name
  the screen, the string, or the assertion. "Reads better" cannot be finished.
- Name a place a reader can open, not an internal category.

## Branches

Named after the work, never after a person, a ticket number alone, or a generated codename:
`<short-work-name>-<issue-number>`. Somebody reading a branch list should be able to tell what each
one is for.

## Pull requests

- **The template is not optional.** Behavior, State, Failure modes, Tests, Unverified, Rollback.
  Where something was not verified, write "not verified" in plain words.
- **The PR references its issue** with a closing keyword.
- **Every required check passes before merge.** A red check is investigated and written down. It is
  never hidden, skipped, or silenced to make a dashboard look clean. Deleting a failing test,
  disabling a lint rule, or adding `continue-on-error` to go green is not allowed.
- **A newly added check that goes red is a backlog, not a regression.** Switching on a check for a
  surface that never had one exposes work that was already there. File it and fix it separately.
- **Review conversations are resolved individually**, by the person who can say the point was
  addressed. Not bulk-dismissed.

## Review

Two lanes, by risk:

- **Ordinary work** merges once the checks are green and the owner has approved it.
- **Higher-risk paths need a second person**, and the author cannot be that person: payments,
  authentication, authorization rules, server functions, CI configuration, and anything that
  deploys. Where neither reviewer can competently judge the implementation, an independent
  specialist reviews it.

## Secrets

Never paste a secret into a commit, an issue, a pull request, a log, a screenshot, or command
output. Refer to a secret by its **name**, never its value. If a value is ever exposed, rotate it at
the source first, then write down where it appeared and what was done. Deleting the message is not
rotation.
