# Contributing

The full contribution guide lives in [`CONTRIBUTING.md`](https://github.com/SWE-574/SWE-574-3/blob/main/CONTRIBUTING.md) in the repo. This page is a quick reference covering the things people get wrong most often.

## Branch names

```
<type>/<issue-number>-<short-description>
```

`type` is one of `feature`, `fix`, `hotfix`, `docs`, `refactor`, `test`, `chore`. Examples: `feature/42-group-offer-voting`, `fix/17-ranking-null-pointer`, `docs/8-update-api-list`.

Branch off `main`, keep branches short-lived, delete after merge. Never force-push to `main`.

## Commit messages

Conventional Commits, no exceptions:

```
<type>(<scope>): <imperative summary>

<optional body>

Closes #<issue>
```

Summary line stays under 72 characters and has no trailing period. Every commit references an issue (in the branch name, the message, and the PR description).

## Pull requests

- One PR per issue. The branch name carries the issue number.
- Include a short description of the change and a test plan.
- At least one approving review before merge. Author merges, not the reviewer.
- All CI checks must pass: backend pytest with the 70% coverage gate, frontend Vitest, lint.
- Both backend and frontend changes need tests: at least one happy path and one error path for new endpoints; component coverage for new UI.

## Code review

Reviews catch correctness, security, and consistency. We are not chasing style; the linter does that. If a comment is unclear, ask. If a comment is wrong, push back with reasoning.

## Issue hygiene

We use the labels documented in [Issue Labels](Issue-Labels.md). Every PR closes at least one issue. If a piece of work doesn't fit any open issue, open one before starting the branch.
