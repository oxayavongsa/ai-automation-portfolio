# Payroll & Tax Law Watch: Self-Maintaining Compliance Agent

A weekly scheduled agent that watches official IRS, SSA, California EDD/DIR and US Department of Labor updates, decides which ones affect a small-business bookkeeping and payroll web app, and then **patches, tests and deploys the app itself**, with a human-review branch for anything ambiguous.

**Status:** running weekly since November 2026 on the live product [Lazy Accounting](https://lazyaccounting.com) (open core: [lazy-accounting-core](https://github.com/oxayavongsa/lazy-accounting-core))

## Problem

Payroll and tax software goes stale quietly. Rates, wage bases, mileage rates, form fields and required notices change several times a year, and a solo founder can't read every agency newsroom every week. A missed change means wrong withholding or a rejected filing for customers.

## What it does each week

| Step | Action |
|---|---|
| 1. Scan | Web search over the last 7 to 10 days of official sources only: irs.gov, ssa.gov, edd.ca.gov, dir.ca.gov, dol.gov, treasury.gov, federalregister.gov. News articles are pointers, never the basis for a change |
| 2. Triage | Keeps items that touch the app or its customers: new or changed forms (W-2, W-4, 941, 940, 1099, DE 4, DE 9/9C), rates and tables (SDI, UI/ETT, Social Security wage base, mileage), deadlines, employee-rights notices. Drops general news and anything already handled |
| 3. Patch | Clones the repo, reads the deploy runbook, makes the smallest correct change in the tax-year data, and checks form field names against the current official PDF |
| 4. Test | Syntax-checks the app script, loads the worker module, and runs the affected math in headless Playwright with the API mocked |
| 5. Ship | Deploys per the runbook, confirms the live URLs return 200, commits and pushes |
| 6. Notify customers | Adds an in-app notice row when customers must act (payroll audience only for payroll items; email only when there is a deadline) |
| 7. Report | One short message to the owner only if something changed or needs a decision. Silent weeks stay silent |

```mermaid
flowchart LR
    S[🔎 Official sources<br/>IRS · SSA · EDD · DIR · DOL] --> T{Affects the app?}
    T -->|no| Q[Finish quietly]
    T -->|yes| U{Clear and safe?}
    U -->|ambiguous / changes filed amounts| B[Branch + explain to owner]
    U -->|clear| P[Smallest patch in tax-year data]
    P --> X[Syntax check + Playwright math test]
    X --> D[Deploy + verify 200]
    D --> N[Customer notice if action needed]
    D --> R[📱 Short change report]
```

## Guardrails

- **Official sources only.** Every change cites an agency URL; secondary news can only trigger a lookup.
- **Smallest correct change.** Data tables, not logic rewrites.
- **Human gate for risk.** If a change is ambiguous, legally uncertain, or would alter money amounts customers already filed, the agent prepares it on a branch and explains it instead of deploying.
- **Test before ship.** No deploy without a passing syntax check and a mocked end-to-end math run.
- **No noise.** No "nothing new" messages.

## Stack

Claude (scheduled agent) · web search · Git/GitHub · Cloudflare Workers + D1 · Playwright · Node

See [agent-prompt.md](agent-prompt.md) for the sanitized prompt.
