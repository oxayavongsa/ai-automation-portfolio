# Market Pattern Research Agents (Daily Log + Weekly Review)

Two scheduled agents that turn day-trading study into a disciplined research process: a weekday agent simulates an opening-range-breakout (ORB) rule set on the day's real 5-minute bars and logs the result, and a Sunday agent backtests every pattern under test, adds positioning data (CFTC COT, insider filings, 13F) and recent quant papers, and writes the week-ahead plan with base rates.

**Status:** running since November 2026. Research and paper-trading only; the agents never place orders.

## Problem

Most retail pattern "edges" are anecdotes: a few memorable days, many untracked variants, no sample sizes. The goal was a log that behaves like an institutional research desk: fixed rules, every day recorded, hit rates with sample sizes, and explicit anti-overfitting rules.

## Agent 1: End-of-day pattern log (weekdays after the close)

| Step | Action |
|---|---|
| 1. Data | Official closes and regular-hours 5-min bars for SPY and QQQ (stand-ins for ES/NQ), SPX/NDX/VIX quotes, BTC; 2-3 searches for the day's drivers. Times computed with time-zone libraries, never fixed offsets |
| 2. Simulate | Runs the ORB rules exactly: 15-min range, entry on the first breakout bar close, stop at range midpoint, 2R target, max 2 trades, flat by 11:00 ET; result in R net of slippage. Also computes SPY's volume-profile POC and value area |
| 3. Log | Completes the day's row in a research doc and updates a running scoreboard (trades, win rate, average R, total R per symbol) |
| 4. Patterns | Updates the "patterns being tested" table (e.g. ORB on narrow-range days, after big gaps). "Reliable" only after 20+ observations at 65%+; "Rejected" after 20+ with no edge. Counts variants for a later deflated-Sharpe check |
| 5. Alert | Notifies only on a 2%+ index move, VIX above 30, a surprise Fed action, or a pattern changing status |

## Agent 2: Weekly review (Sunday)

| Step | Action |
|---|---|
| 1. Backtest | Tests each pattern under study over 1-3 years of daily bars and records historical sample size and hit rate next to the live results |
| 2. Positioning | CFTC Commitments of Traders (equity index, Treasury, dollar, Bitcoin futures), SEC Form 4 insider clusters, 13F changes in season, Fed balance sheet and yield/DXY trend |
| 3. Research | Summarizes 1-2 recent quantitative finance papers (SSRN / arXiv q-fin) and what each means for the system |
| 4. Week ahead | Economic calendar, major earnings, crypto events; three things to watch with historical odds and sample sizes |
| 5. Report | Dated weekly entry in the research doc and a 2-3 line push summary |

```mermaid
flowchart LR
    B[📈 5-min bars<br/>SPY · QQQ] --> S[Simulate ORB rules]
    S --> L[(Research doc<br/>pattern log + scoreboard)]
    L --> G{20+ obs?}
    G -->|65%+ hit| RL[Reliable]
    G -->|no edge| RJ[Rejected]
    L --> W[🤖 Sunday review]
    H[📊 1-3 yr backtest] --> W
    C[COT · Form 4 · 13F · Fed H.4.1] --> W
    P[📄 Quant papers] --> W
    W --> N[📱 Week-ahead odds]
```

## Guardrails

- **Read-only.** Market data and research only; no order placement, no account access beyond quotes and history.
- **Anti-overfitting.** Fixed rules, logged variant counts, minimum sample sizes before any label, base rates instead of predictions.
- **Quiet by default.** The daily agent alerts only on defined market events.

## Stack

Claude (scheduled agents) · brokerage market-data API (quotes, historicals) · web search · arXiv/SSRN · Python (zoneinfo, pandas-style bar math) · Claude Docs as the research notebook
