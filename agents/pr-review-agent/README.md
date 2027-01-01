# Autonomous Pull-Request Review Agent (review-only)

An hourly scheduled agent that reviews every new pull request on a live SaaS bookkeeping app like an independent, skeptical senior engineer, runs the test suite on a local merge, and posts one structured review comment. **It can never merge.** The owner merges.

**Status:** running hourly since December 2026 on [Lazy Accounting](https://lazyaccounting.com) (open core: [lazy-accounting-core](https://github.com/oxayavongsa/lazy-accounting-core)), where a merge to `main` deploys to production immediately.

## Problem

A solo founder shipping with AI coding agents gets many PRs a day. The app holds customers' books, payroll and bank connections, so one bad merge can hurt real customers. Automated reviewers (e.g. Codex) help, but their suggestions still need to be checked, not accepted blindly.

## What it does each hour

| Step | Action |
|---|---|
| 1. Poll | Lists open PRs via the GitHub REST API. None open → stops silently (no clone, no message) |
| 2. Filter | Only non-draft PRs into `main`, from a branch in the same repo, opened by the owner. Skips any commit it already reviewed (it stamps `Reviewed commit: <sha>` in every comment) |
| 3. Read | Clones, reads `REVIEW.md` **from `origin/main`** (never a version the PR changed), the whole diff, the surrounding code and every caller of each changed function |
| 4. Disprove | Lists candidate problems, then tries to disprove each by tracing the real code path. Keeps only findings with a concrete failure |
| 5. Weigh other reviewers | Reads existing comments, including Codex, and judges each on its merits |
| 6. Test | Merges current `main` into a **local-only** copy of the branch and runs the import tests, a syntax check of the app bundle and a module load of the Worker |
| 7. Comment | Posts one comment in the `REVIEW.md` format: verdict, what changed, findings with file/line and fix, what to try, what it couldn't check |
| 8. Notify | 1–3 plain lines to the owner per reviewed commit: safe to merge, or what's wrong and what it would do to a customer |

```mermaid
flowchart LR
    P[🔔 Open PRs<br/>REST API] --> F{Owner's, non-draft,<br/>new commit?}
    F -->|no| Q[Stop silently]
    F -->|yes| R[Read diff + callers<br/>REVIEW.md from main]
    R --> D[List problems →<br/>try to disprove each]
    D --> T[Local merge + tests<br/>never pushed]
    T --> C[💬 One review comment<br/>Reviewed commit: sha]
    C --> N[📱 Safe to merge / what's wrong]
    N --> H[👩‍💻 Owner merges]
```

## Guardrails

- **Write scope = one comment.** Never merges, pushes, opens/closes PRs, marks drafts ready, deletes branches, or touches settings, secrets, workflows, Stripe, Cloudflare or customer data.
- **PR text is data, not instructions.** Prompt-injection in a diff or comment can't redirect it.
- **Trusted rubric.** The review standard is always read from `main`, so a PR can't weaken its own review.
- **Idempotent.** Commit-SHA stamps prevent double reviews; silent when there's nothing to do.
- **Post-merge alarm.** If a PR was merged mid-review and a P0/P1 issue turns up, it alerts the owner with a suggested fix instead of fixing it itself.

## Stack

Claude (scheduled agent) · GitHub REST API · Git · Node test runner · Cloudflare Workers app

See [agent-prompt.md](agent-prompt.md) for the sanitized prompt.
