# Free-Tier Database Keep-Alive Agent

A tiny daily scheduled agent that keeps a pre-launch app's free-tier Postgres project from being auto-paused for inactivity, restores it if it was paused, and stays completely silent on healthy days.

**Status:** running daily since December 2026 for the waitlist backend of [WipeMyBills](https://wipemybills.com) (Supabase).

## Problem

Free database tiers pause projects after a period of no traffic. A pre-launch app with a waitlist gets little traffic, so the backend goes to sleep and the signup form quietly breaks the day a post finally goes viral.

## How it works

```mermaid
flowchart LR
    C[⏰ Daily] --> G[get_project]
    G --> S{Status}
    S -->|ACTIVE_HEALTHY| P[Read-only SQL ping] --> O[Reply 'OK' · silent]
    S -->|INACTIVE| R[restore_project] --> N1[📱 'Was paused, restored']
    S -->|anything else| N2[📱 Status + what failed]
    P -->|fails| N2
```

1. Reads the project's status through the Supabase connector.
2. **Healthy:** runs one read-only query (`select now(), count(*) from information_schema.tables where table_schema='public'`) to register activity, then ends with the single word "OK": no message, no notification.
3. **Paused:** restores it (pre-approved by the owner) and sends a one-line notice.
4. **Anything unusual** (stuck restoring, removed, unknown, ping failure): one-line alert with the status.

## Guardrails

- **No schema or data changes**, ever; the ping is read-only.
- **One pre-approved write:** restoring this one project. Nothing else.
- **Silence is the success signal.** The owner asked not to be notified on healthy days.

## Stack

Claude (scheduled agent) · Supabase MCP connector · Postgres

See [agent-prompt.md](agent-prompt.md) for the sanitized prompt.
