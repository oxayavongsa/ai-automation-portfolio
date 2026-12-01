# Weekly Shorts Research & Script Agent

A scheduled agent that runs a faceless YouTube channel's weekly content pipeline end to end: it researches what is getting views **and** what pays, ranks ten ideas with evidence, writes the two best as fully cited Shorts scripts with long-form outlines, and produces shot-by-shot image-to-video prompts for an animated robot host.

**Status:** running weekly since November 2026 for the [NovardAI](https://www.novard.ai) channel (finance & business + tech & AI)

## Problem

Short-form channels live or die on topic choice, and the best topics combine high views with a high RPM niche. Doing that research, writing tight 45-second scripts, verifying every number, and briefing a video model shot by shot takes most of a weekend.

## Pipeline

| Step | Action |
|---|---|
| 1. Research | YouTube Data API (via Composio) for the most-viewed Shorts and long-form videos of the last 7 and 30 days in both niches (title, channel, views, date, length, hook style), plus web search for this week's news and current monetization/RPM data |
| 2. Rank | 10 ideas (5 per niche) scored on viral + monetization potential, one line of evidence each; reads the last few packs so no topic repeats |
| 3. Write | Top 2: three hook options, a 110-130 word script with a loop ending, a scene list, title under 60 chars, sourced description, 8-12 tags, and a 6-8 minute long-form outline |
| 4. Verify | Every number is checked against its source before it is written; sources carry link + access date |
| 5. Video prompts | One image-to-video prompt per 5-8 s shot (9:16, 1080x1920) that restates the mascot's exact design, expression, lip-synced mouth, on-screen chart/caption and spoken line |
| 6. Deliver | One markdown pack uploaded to cloud storage with a size check, then a 3-line summary to the owner |

```mermaid
flowchart LR
    Y[📺 YouTube Data API<br/>top Shorts 7d / 30d] --> R[🤖 Rank 10 ideas<br/>views × RPM]
    W[🔎 Web: news + RPM data] --> R
    H[(Past packs)] -->|no repeats| R
    R --> S[Write top 2 scripts<br/>hooks · loop · scenes]
    S --> V{Every number<br/>verified + cited?}
    V -->|yes| P[Shot-by-shot<br/>image-to-video prompts]
    V -->|no| F[Flag in report]
    P --> O[☁️ Weekly pack .md]
    O --> M[📱 2 titles + key stat]
```

## Design decisions

- **Evidence-ranked ideas.** Each idea carries a concrete stat ("similar Short got 2.1M views in 9 days") so topic choice is reviewable.
- **Consistent character.** Every shot prompt restates the host's full visual spec, so separate generations stay on-model.
- **Education, not advice.** Finance scripts are explicitly non-advice, no picks, and every figure is cited.
- **Loop endings.** Scripts end on a line that flows back into the hook to lift rewatch rate.

## Stack

Claude (scheduled agent) · Composio (YouTube Data API, cloud storage) · web search · image-to-video model (Grok Imagine)

See [agent-prompt.md](agent-prompt.md) for the sanitized prompt.
