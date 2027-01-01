# Regulatory Document Change Watch → Course Impact Report

A twice-weekly scheduled agent that watches a state agency for a new edition of the official handbook an online certification course is built on. When it changes, the agent diffs the new PDF against the old one **and against every lesson, narration script, quiz question and flashcard in the course**, then writes a single impact report.

**Status:** running since December 2026 for an AI-driven, state-approval-track notary prep course (Notary Stack Academy). Ends itself once the new edition is found.

## Problem

An exam-prep course must teach the state's exact wording. When the agency quietly posts a new handbook (sometimes under a new file name), every lesson, audio clip and exam question that quotes the old text becomes wrong, and nobody finds out until a student fails.

## How it works

| Step | Action |
|---|---|
| 1. Check | Finds the current handbook and sample-workbook PDFs through the agency's pages (also looks for a newly named edition), downloads them and compares **SHA-256** to stored baselines |
| 2. Verify | A changed hash isn't proof: it opens the PDF and reads the edition year on the cover |
| 3. Decide | Nothing new → silent. Site unreachable → never claims "no change". Fixed check-in dates send one short status note |
| 4. Compare | Script-based text diff old vs. new, then against all course data files (lessons, 43 narration scripts, opener video scripts, quiz bank, practice exams, activities, flip cards). Rules, fines, fees and deadlines are re-checked against the PDF page itself, twice |
| 5. Report | One doc: what changed (with page/code section), a table of every affected course item (now says / handbook says / action), which audio or video must be re-recorded, exam topics the course doesn't teach yet, and conflicts flagged as questions for the agency, never guessed |
| 6. Close out | One short message with the count of affected items and the top 2–3, then turns its own schedule off |

```mermaid
flowchart LR
    A[🏛️ Agency pages] --> H{SHA-256 changed?}
    H -->|no| Q[Silent]
    H -->|yes| Y{Cover says<br/>new edition?}
    Y -->|no| Q
    Y -->|yes| D[Diff old vs new PDF]
    D --> C[Diff vs every lesson,<br/>script, quiz, card]
    C --> R[📄 Impact report<br/>+ re-record list]
    R --> N[📱 One message]
    N --> X[⏹️ Disable own schedule]
```

## Guardrails

- **Read-only.** Never edits the course, spends generation credits, contacts the agency, or files anything.
- **State text is sacred.** Differences are proposed as explanation/question changes, never as edits to the official wording.
- **Honest failure.** An unreachable site is reported as "couldn't check", not "nothing changed".
- **Self-terminating.** Disables its own scheduled task after delivering the report.

## Stack

Claude (scheduled agent) · curl + sha256 · PDF text extraction · scripted text diff · Claude Docs

See [agent-prompt.md](agent-prompt.md) for the sanitized prompt.
