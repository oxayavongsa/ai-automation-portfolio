# Local Social Autoposter (browser agent, free posts only)

A daily scheduled **browser-automation agent** that publishes a rotating 14-day content calendar for a local mobile-mechanic business to a neighborhood social network: once on the business page and once in a local jobs/services group, each with its matching image. It runs in a real signed-in browser and never spends money.

**Status:** posting daily since late November 2026 for a Sacramento-area mobile mechanic business.

## Problem

Neighborhood platforms are the highest-intent free channel for a local service business, but posting every day by hand is the first thing a busy owner drops. The platforms also push paid "boost" upsells at every step.

## How it works

| Step | Action |
|---|---|
| 1. Pick the day | `day = ((today − start_date) mod 14) + 1`, in the business's time zone |
| 2. Load content | Reads "Day N" from a shared content doc (copy, bullets, contact line) and the matching Day-N image from an asset artifact |
| 3. Open browser | Drives the owner's browser via a browser-control tool; if it lands on a login page it stops and asks the owner to sign in (never types a password) |
| 4. Post A | Switches identity to the business page, opens the composer (the free **Post** button, never Ads), types the text, uploads the image to the hidden file input, screenshots to verify, posts, dismisses the "create ad" upsell with **Not now** |
| 5. Post B | Switches back to the personal profile, opens the local group, same post + image |
| 6. Verify | Confirms both posts appear at the top of each feed, closes its tab |
| 7. Report | Silent on success; notifies only on sign-out, CAPTCHA, post error, account warning or unreachable computer |

```mermaid
flowchart LR
    C[🗓️ Day = date mod 14] --> T[📄 Day-N copy<br/>+ 🖼️ Day-N image]
    T --> B[🌐 Signed-in browser]
    B --> L{Logged in?}
    L -->|no| N[📱 Ask owner to sign in]
    L -->|yes| P1[Business page post]
    P1 --> P2[Local group post]
    P2 --> V{Both visible?}
    V -->|yes| S[Silent ✅]
    V -->|no| N
```

## Guardrails

- **Free posts only.** Never creates, boosts or pays for an ad; always clicks "Not now" on upsell popups and never opens the ads manager.
- **No credentials.** Never types a password; a sign-out stops the run.
- **Idempotent.** If today's post already exists in a destination, it skips it, so a retry can't double-post.
- **Quiet on success.** Messages the owner only when something needs a human.

## Stack

Claude (scheduled agent) · browser automation (Claude in Chrome) · Claude Docs content calendar · artifact-hosted images

See [agent-prompt.md](agent-prompt.md) for the sanitized prompt.
