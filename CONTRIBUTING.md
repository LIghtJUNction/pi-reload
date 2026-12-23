# Contributing to pi-reload

Maintain the small Pi runtime reload extension and its existing event/command contract. Keep queued requests distinct from completed reloads.

## Local verification

Use Node.js 22.18+ (native TypeScript stripping) and npm.

```sh
npm ci --ignore-scripts --legacy-peer-deps
npm test
npm pack --dry-run
```

Unit tests use a simulated Pi API. If changing integration behavior, test a disposable local Pi session and report that separately, with no live credentials; verify that reload is submitted only after the agent settles, merged requests stay single, abort cancels a pending reload, and errors propagate.

## Review evidence

State Pi/runtime version, event sequence, expected queue transition and actual result. Preserve the command bridge and explicit prompt expansion behavior; avoid simulated keyboard or terminal input. Do not trigger a reload in a user's active session solely for testing. Tagging and publishing are maintainer actions described in RELEASING.md; ordinary PRs do not trigger release CI.


## Contribution workflow

Use the account-level shared issue and PR templates and submit one focused branch from the default branch. Search existing discussions, state the problem and reproduction, list actual checks and unverified behavior, and keep unrelated changes out of the review. Security-sensitive information belongs in private vulnerability reporting if enabled, or a private maintainer contact; omit credentials and private content.

Contributions must be yours to submit and compatible with the existing [MIT license](LICENSE). Preserve all applicable notices. Human and AI-assisted contributions follow the same evidence and review standard.
