<!--
The six headings below are the point of this template. Fill them in rather than
deleting them: a reviewer reads Behavior, Unverified and Rollback first, and a PR
that answers only "what I changed" cannot be reviewed without reading the diff.

Where something was not verified, write "not verified" in plain words. Implying
confidence nobody has is the failure this template exists to prevent.
-->

Closes #

## Behavior

<!-- What changed from the point of view of somebody using the product, in one or
     two sentences. Not the implementation. -->

## State

<!-- Where the state lives (a component, a database path, a secret name, a config
     value) and who else reads or writes it. -->

## Failure modes

<!-- What breaks if this is wrong, what the user sees when it does, and whether it
     fails closed or open. -->

## Tests

<!-- The exact commands and their results, naming the environment.
     "412 passed in 19s" beats "tests pass". If a suite was not run, say which. -->

## Unverified

<!-- What this change does NOT prove.

     A passing test proves only the behaviour that test exercised. It does not
     prove behaviour on a real device, payment behaviour, authorization safety, or
     that a deployment will succeed. Keep those in mind here unless they were
     genuinely exercised. -->

## Rollback

<!-- The exact way back: the commit to revert, the flag to flip, the deploy to
     re-run. Say so explicitly when a data migration makes it one way. -->
