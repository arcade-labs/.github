# .github

Organization-wide GitHub defaults for `arcade-labs`.

GitHub reads this repository automatically. A file here applies to **every repository in the
organization that does not have its own copy**, so the pull request template below is available
everywhere without being copied into each repo, and a repository that wants something different
overrides it locally.

| File | What it does |
|---|---|
| `.github/PULL_REQUEST_TEMPLATE.md` | The default pull request body: Behavior, State, Failure modes, Tests, Unverified, Rollback |
| `CONTRIBUTING.md` | Issue-first workflow, branch naming, what a pull request has to carry, the two review lanes, and the rule about secrets |

## 🔴 This repository is PUBLIC, and it stays generic

Anything here is readable by anybody on the internet, whether or not they have access to our code.

**So it holds process defaults and nothing else.** No operational detail, no infrastructure, no
incident records, no environment or project names, no runbooks, no credentials of any kind, not even
their names.

**Internal operational documents live in `arcade-labs/engineering-governance`, which is private.**
That is where the CI shutdown protocol and its siblings belong. If a document would tell a stranger
how our systems are arranged or how to reach them, it goes there, not here.

When in doubt, put it in the private repository. Moving a document from private to public is a
decision somebody makes on purpose; the other direction does not undo the fact that it was public.
