# Review rules

Rules for anyone reviewing a change in this repo, human or agent. Read this before reviewing. This file is yours: edit
it freely, repo-kit never rewrites it.

## Blockers

Report these, and nothing else counts as a blocker. Each needs a file and line, and why it is wrong.

- A bug: wrong behaviour, a crash, or data loss on a path that can happen.
- A security problem: a secret in the diff, an injection, a check that can be bypassed.
- A broken contract: a public API, file format or config key changed without its docs and callers.
- Missing tests for new behaviour, or a test that can't fail.
- A change that breaks this repo's own rules (see Repo-specific rules below).

## Nits

Optional polish. Give at most 5 per review, the ones that matter most, and mark each `nit:`. Never block on a nit.

## Out of scope

Don't comment on these:

- Style the formatter or linter already enforces.
- Code the change didn't touch, unless the change makes it wrong.
- Renames, rewrites or refactors the author didn't ask for.
- Merge, version and changelog handling: release tooling owns them.

## Repo-specific rules

Add this repo's own review rules here, such as invariants to protect, files that need extra care, or checks to run.
