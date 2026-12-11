# 🌸 Flower Team: a multi-agent studio that writes 100 cinematic Python lessons

<img src="https://img.shields.io/badge/Claude-orchestrator_+_11_sub--agents-D97757" /> <img src="https://img.shields.io/badge/Python-3.14_verified-3776AB?logo=python&logoColor=white" /> <img src="https://img.shields.io/badge/ElevenLabs-Veo_lip--sync_pipeline-FFD166" /> <img src="https://img.shields.io/badge/Meshy-3D_characters-7C3AED" /> <img src="https://img.shields.io/badge/output-100_episodes-14B8A6" />

**Novi's Python for AI** is a YouTube teaching series for the NovardAI channel: 10 series × 10 episodes that take a total beginner from `print()` to training a neural network and running a Hugging Face model. The **Flower Team** writes it: a crew of 11 Claude sub-agents, each named after a flower, run by a Chief-of-Staff orchestrator (Elle). Every episode is researched from real books, has its code verified on Python 3.14, and ships with a script, timing, a thumbnail, a description, a study guide and flashcards.

![Series map](series-map.png)

---

## 🎬 The show

![The classroom](classroom.jpg)

- **Hosts:** Novi (navy TV-head robot, the teacher) leads. Spark (coral hood, golden ponytail) joins for back-and-forth, and they turn to each other when they talk. Every speaking shot is lip-synced.
- **Set:** an adult evening community-college classroom with a whiteboard, a computer lab and a lecture-hall stage. Cinematic 3D cutaways make the concepts visible: variables as labeled boxes on a shelf, a list as a train, tensors as glowing number cubes.
- **The hook:** after every class, a mysterious line of Python appears on the whiteboard. Each lesson decodes the new line. All 100 lines assemble **NOVA**, a tiny AI assistant, and the finale reveals who the Ghost Coder is.
- **Format:** 8-12 minutes each: cold open, the idea, live code, where AI uses this, common mistakes, homework, then the cliffhanger. Each episode is cut into one Short.

---

## 👥 The team

![Flower Team](flower-team-lineup.jpg)

**Built in 3D:** each design became a textured, rigged and animated model (idle · walk · talk · wave · sit), plus a high-detail print-ready version.

![Flower Team in 3D](flower-team-3d.jpg)

| Agent | Role |
|---|---|
| **Elle** ⭐ | Orchestrator: writes the bible, assigns series, runs paid video production, delivers |
| **Rose** 🌹 | Team lead and QA: runnable code, current facts, ghost-line continuity, brand rules |
| **Lily · Iris · Daisy · Violet · Jasmine** | Writers: Basics · Control Flow · Data Structures · Functions · OOP |
| **Orchid · Lotus · Poppy · Dahlia · Magnolia** | Writers: Errors & Files · Modules · Standard Library · Advanced · AI Stack |

The characters were designed as image sheets, then built as rigged, animated 3D models (Meshy image-to-3D, then a rig, then idle, walk, talk, wave and sit clips) so they can live in the [Novard HQ](../novard-hq-ai-workforce/) 3D office.

---

## ⚙️ How it works

```mermaid
flowchart LR
    O[👩‍💼 Owner request] --> E[⭐ Elle<br/>series bible + episode map + JSON schema]
    E -->|10 parallel briefs| W[🌸 10 writer agents]
    subgraph Research
      B1[📘 Lutz, Learning Python]
      B2[📗 Official Python 3.14 docs]
      B3[🔥 PyTorch tutorials]
      B4[🤗 Hugging Face course]
      B5[🌐 Dated 2026 web sources]
    end
    Research --> W
    W -->|run every example on Python 3.14| J[(100 episode JSON files)]
    J --> R[🌹 Rose QA]
    R --> D[📄 build_docs.py<br/>study guide PDF · flashcard CSV · practice .py · plan]
    R --> V[🎥 Pilot production<br/>stills → Veo clips → lip-sync voice swap → build]
    D --> S[(Cloud storage + second brain)]
    V --> S
```

**One episode = one JSON contract.** Each writer fills the same schema: title, thumbnail options (scored on curiosity, clarity and truth), hook, plot, timed beats with exact lines (20 words max, each one flagged for lip-sync), code and output cards, 3D cutaway shots, examples with their real output, "where AI uses this" (dated and sourced), mistakes, homework with its solution, the ghost line, YouTube description and chapters, a Short cut, a pinned comment, a community poll, a study guide, 15-20 flashcards, and a runnable practice file. A builder script turns that one file into everything else.

```mermaid
flowchart TB
    J[S01E01.json] --> P[Study guide PDF<br/>summary · key terms · cheat sheet · examples · practice · answers]
    J --> F[Flashcards CSV<br/>Quizlet / Anki import + cut-out cards]
    J --> C[Practice .py]
    J --> M[Series plan doc<br/>timing breakdown · script beats · description · thumbnail]
    J --> V[Shot list for video<br/>lip-sync lines vs voice-over B-roll]
```

---

## 🛡️ Guardrails

- **Real outputs only.** Every code example, homework solution and practice file is executed on Python 3.14 and its actual output is pasted in. Nothing is invented.
- **Books first, then verify.** Concepts come from the books (with page citations), syntax is checked against the official 3.14 docs, and anything the 2009 book teaches that has since changed is called out.
- **Current AI facts** are dated and sourced; anything unconfirmed is labeled "reported".
- **Spend gate:** the writers plan for free. Video and 3D credits are spent only on what the owner approved (one pilot episode first).
- **Brand rules** are written into every brief: a locked cast look, locked voices, lip sync whenever a speaker is on screen, the mouth stays on-model, and adult real-world settings.

## 🧰 Stack
Claude (orchestrator + sub-agents) · Python 3.14 · ReportLab · Pillow · ElevenLabs (image, Veo 3.1 Lite video, voice changer, speech-to-text) · Meshy (image-to-3D, rigging, animation) · OneDrive via Composio · Markdown second brain

*Characters and scenes are AI-generated. Sanitized for public view: no keys, IDs or private data.*
