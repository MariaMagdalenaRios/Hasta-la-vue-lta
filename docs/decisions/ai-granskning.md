# Decision: AI Review Is a Suggestion, Not a Gate

**Date:** 2026-12-07
**Status:** Accepted for M11

**Decision:** The AI review comments on every pull request, and a human reads it. It may not block a merge, approve a PR, or change code. The job is never a required check.

## Context

Today a teammate reviews every PR, and the pipeline already catches a lot without AI: tests (Integration), lint and type checks (Kvalitet), security scanning (Säkerhet), the performance budget (Prestanda) and the build (Bygg). The AI review only reads the diff in `client/src` and `api/src`. It does not see the rest of the repo, the PR description or our decisions.

## Alternatives

| | What we chose | What we rejected |
|---|---|---|
| What the step may do | Post one comment per push. A human decides what to do with it | Fail the PR when the model finds a problem (a required check) |
| When the model is wrong | A human replies with the reason and moves on. Nothing is blocked | The author must fix a false alarm or wait for an override |
| When the service is down or the key is gone | The comment says it was skipped. The job stays green (`continue-on-error`, exit 0) | The PR cannot merge until the service is back |
| Cost for us | A few cents per review (about $0.01–0.03 so far), under a minute of waiting, and the time to read the comment | Same money, but also blocked PRs and time spent arguing with the model |

## Rationale

The evaluation in `docs/ai-in-pipeline.md` is small: of the three points, two were hits and one was a miss. The one real finding, a contrast ratio of 4.48:1 against the 4.5:1 limit, was correct and cheap to fix. The miss shows what the model cannot know: it never saw that tests were missing or how the data is spaced. Three points do not show that it is right often enough to stop a merge, and a wrong block costs more than a missed hint. As a suggestion it adds a cheap second pair of eyes, and a human still reviews everything.

## What Would Make Us Change

- A measured hit rate that stays high over many PRs (for example most findings correct over 20 or more reviews), with few false alarms. Then we could make the most serious category, such as security findings, a required check.
- A real bug that the AI flagged and the human reviewer missed. That would show the comment deserves more weight.

## Consequences

The author reads the AI comment before asking for review and answers each point. The human reviewer cannot assume the AI covered the PR: tests, design and anything outside the diff are still theirs to check. The diff, which can include source code, is sent to Anthropic (see `docs/ai-in-pipeline.md` for retention and training).
