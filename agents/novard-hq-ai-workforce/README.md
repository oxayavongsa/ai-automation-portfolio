# 🏢 Novard HQ — a 3D office for a one-founder AI workforce

<img src="https://img.shields.io/badge/Three.js-3D-000000?logo=threedotjs" /> <img src="https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white" /> <img src="https://img.shields.io/badge/Claude-Chief_of_Staff-D97757" /> <img src="https://img.shields.io/badge/ElevenLabs-voice_agents-FFD166" /> <img src="https://img.shields.io/badge/multi--LLM-Claude·Grok·ChatGPT·Muse·Meta_AI-14B8A6" />

Novard HQ turns a team of AI agents into **19 animated 3D characters** in a live office. Each one has a desk, a job, a status light and its own voice. The scene reads live state (tasks, approvals, activity), so when an agent is working, waiting on approval or on break, you can see it.

## 🎬 Showcase

[![Novard HQ showcase — click to watch](novard-preview.gif)](novard-showcase.mp4)

▶ **[Watch the 48-second showcase (MP4)](novard-showcase.mp4)**: a tour of the office, fast-forward through Vision Command, close-ups of 13 of the team, and slow-mo on the Brain.

![Novard HQ character sheet](character-sheet.png)

---

## 🧭 How it works

| Layer | What it does |
|---|---|
| **3D world** | Three.js scene with an **Office**, a **City** and a **Brain** view. Rigged GLB characters share one animation library (walk, sit, type, talk, dance). |
| **Live state** | A Cloudflare Worker serves `/api/state`: agents, status, current task, activity feed and an approvals queue. It syncs every hour. |
| **Approvals** | Anything that spends money, goes live or contacts a customer lands in **Needs You**. The owner taps approve, snooze or no, and the decision goes back to the right agent. |
| **Voice** | Every character has its own ElevenLabs conversational agent: tap **Talk to …**, or say **"Hey Elle"** to reach the Chief of Staff. |
| **Status colours** | 🟢 working · ⚪ on break · 🟡 needs you · 🔴 stuck · 🔵 done. Desk monitors and name tags change colour to match. |

---

## 👥 The cast

### Team-Elle (13 agents, one office floor)

| Character | Title | What they do | LLM | Look |
|---|---|---|---|---|
| **Elle** ⭐ | Chief of Staff | Runs the team, assigns work, checks every agent's output before anything ships | Claude | Long dark hair, charcoal blazer; sits at the large lead desk |
| **Mira** | Social Media Manager | Listings, posts, daily ads, errands | Muse | Curly top bun, black glasses, black zip hoodie; has her own glass office ("MIRA · SOCIAL") with a ring light |
| **Max** | Head of Research | Research and fact-checking for every business | ChatGPT | Silver hair and beard, glasses, forest-green jacket, tan chinos |
| **Optimus** | Lead Game Engineer | Builds and ships the VR/MR game (builds, tests, store uploads) | Claude | Twists, black hoodie with orange stripes |
| **Quill** | Content Director | Posts, Reels scripts, emails and page copy | Claude | Short bob, yellow jacket, striped tee |
| **Pixel** | Analytics Lead | Tracks what posted where and how it performed (weekly) | Claude | White cap, teal jacket, white tee, black cargos |
| **Atlas** | Records Manager | Keeps cloud files clean and filed in the right business folder (weekly) | Claude | White hair, brown vest, white shirt |
| **Echo** | Front Desk & Calls | AI phone assistant: answers missed calls, logs leads, daily call summary | ElevenLabs | Curly hair, coral blouse, grey pencil skirt |
| **Nick** | Community Outreach | Finds and joins local community groups so posts reach the right people | Claude | Brown suede jacket, white tee, dark jeans |
| **Nexi** | Product Lead | Runs the video-translation product: research, updates, releases | Claude | Long ponytail, black leather jacket, teal world-map tee |
| **Flower Team** | Writers' crew | A sub-agent crew (a lead plus 10 writers) that drafts multi-part video series for the YouTube channel | Claude | Placeholder pod for now: the 11 rigged 3D models are built and move into the office next |
| **Meta AI** | Idea Scout | Lives in smart glasses; turns voice notes into inbox ideas | Meta AI | Navy knit sweater, light grey trousers |
| **Vision** | Executive Producer | Leads the YouTube team (strategy, approvals, final posting) | Grok | Silver hair, sunglasses, navy-white-gold armoured coat with a high collar |

### Vision's Avengers (YouTube team, "Vision Command" room)

| Character | Title | What they do | Look |
|---|---|---|---|
| **Doctor Strange** | Writer & Fact-checker | Long-form and Shorts scripts with scored hooks, on-screen tags, CTAs and titles. Checks every number. | Emerald tunic, gold shoulder armour, orange sash |
| **Iron Man** | Production Lead | Turns scripts into renders, edits and thumbnails with the mascot rig. Runs QC; never publishes. | Dark grey tactical armour, orange accents |
| **Black Widow** | Data Analyst | Every Monday: channel and competitor data → 5–8 ranked topic briefs | White-and-teal suit, high ponytail, tinted visor |
| **Black Panther** | Money Lead | Finds and vets affiliates, sponsors and digital products. No sign-ups or spending without approval. | White suit, gold sun emblem and belt |
| **Spider-Woman** | Growth Lead | TikTok / Instagram / Facebook reposts: titles, descriptions, keywords, pinned comments. Drafts only. | Red-and-white racing suit, goggles on her head, glasses |
| **War Machine** | General Teammate | Overflow work, with its own computer | Navy-and-gold armour, gold bull emblem, glowing visor |

---

## 🔗 How they interact

**Chain of command**

```
            Owner (approves money, publishing, anything live)
                              │
                        ⭐ Elle — Chief of Staff
   ┌──────┬──────┬───────┬────┴───┬──────┬──────┬──────┬──────┬────────┐
  Mira   Max  Optimus  Quill    Pixel  Atlas  Echo   Nick   Nexi   Meta AI
                              │
                        Vision (Executive Producer)
     ┌──────────────┬─────────┼───────────┬──────────────┬─────────────┐
 Doctor Strange  Iron Man  Black Widow  Black Panther  Spider-Woman  War Machine
```

**Real hand-offs**
- **Content loop:** Black Widow picks topics → Doctor Strange writes → Iron Man renders → Vision approves → Spider-Woman drafts reposts → Pixel reports how it did.
- **Business content:** Quill writes → Mira schedules and posts → Pixel tracks → Nick shares in community groups.
- **Leads:** Echo catches a missed call → logs the lead → Elle puts it in front of the owner.
- **Facts:** Max checks claims and numbers for Quill, Doctor Strange and Elle.
- **Housekeeping:** Atlas files anything any agent saves; Elle files decisions into each agent's own notes.
- **Ideas:** Meta AI drops voice notes → Elle routes them to the right agent.

**Life in the office (ambient behaviour)**
When an agent isn't on a live task, the scene runs small social moments, so the office never looks frozen:

| Moment | Where | Example |
|---|---|---|
| ☕ Coffee break | Coffee bar | Two or three agents step away together |
| 📺 Novard TV | Lounge screen | Agents watch the live activity feed |
| 🎓 Training | Whiteboard | "Max is training Atlas & Mira: how to fact-check a number" |
| 💡 Idea lab | Whiteboard | "Pixel, Max & Black Widow — turn FAQs into Reels" |
| 🎬 Watch mode | Whole office | A built-in cinematic camera tours the office, the Brain and the City on its own |
| ⚔️ Debate | Lounge | "Email or Instagram for leads?" — each side argues, then "Okay, fair point" |
| 💃 Fun zone | Dance floor | Short dance break with speech bubbles |
| 🛡️ Huddle | Vision Command | The Avengers gather around Vision |

Agents walk real routes (doors, glass walls), sit at their own desks, and turn to face whoever they're talking to.

---

## 🛡️ Guardrails
- Agents draft; the owner approves anything that spends money, publishes, or contacts a customer.
- Elle reviews every agent's output before it reaches the owner.
- The public repo holds only the design and the roles. The live app, its data, keys and personal details stay private.
