<div align="center">

<img src=".github/assets/logo.jpg" alt="Entertainment Newsroom logo" width="112" height="112" />

# Entertainment Newsroom

**Automated entertainment news for Telegram.**

Update-only entertainment newsroom with editorial scoring and clean presentation.

[![Live](https://img.shields.io/badge/Live-@EntertainmentNewsroom-111111?style=for-the-badge&logo=vercel&logoColor=white)](https://t.me/EntertainmentNewsroom)
[![Telegram%20Newsroom](https://img.shields.io/badge/Telegram%20Newsroom-111111?style=for-the-badge)](#tech-stack)

**[Open Entertainment Newsroom](https://t.me/EntertainmentNewsroom)**

</div>

## Screenshots

<div align="center">

<img src=".github/assets/screenshot-desktop.png" alt="Entertainment Newsroom desktop screenshot" width="820" />

| Phone |
| :---: |
| <img src=".github/assets/screenshot-phone.png" alt="Entertainment Newsroom phone screenshot" width="300" /> |

</div>

## Required secrets

```text
EXA_API_KEY
CEREBRAS_API_KEY
TELEGRAM_BOT_TOKEN
```

No `TELEGRAM_API_ID` or `TELEGRAM_API_HASH` is required. Telegram publishing uses the Bot API Rich Message path already proven by the working BusinessNewsroom implementation.

## Editorial sectors

Exactly three sectors:

- Hollywood
- Indian
- International

There is no sector quota.

## Publication gate

A candidate must score **80/100 or higher** and pass all factual and publication checks.

There is no fixed six-post quota.

## News priority

### Tier 1
1. OTT / Streaming Availability
2. Hindi Dub / Language Availability
3. Upcoming OTT Releases
4. Release Date Confirmations

### Tier 2
5. New Movie / Series Announcements
6. Season Renewals / New Season Updates
7. Trailer Releases
8. First Look / First Glimpse / Posters

### Tier 3
9. Cast / Character Announcements
10. Theatrical Releases / Re-releases
11. Production / Filming Updates
12. OTT Platform Acquisition / Streaming Rights
13. Box Office Updates

Priority is an editorial preference, not a quota. Higher-priority qualifying stories are preferred when scores are otherwise competitive. The 80/100 gate is always required.

## 100-point editorial score

- Significance: 20
- Audience / industry reach: 15
- Event magnitude: 15
- Platform / franchise / IP strength: 10
- Source authority: 15
- Evidence strength: 10
- International relevance: 5
- Recency: 5
- Audience anticipation: 5

The model returns the bounded components; Python calculates the final score.

## Discovery and publishing pipeline

```text
RSS
  ↓
Google News gap fill
  ↓
Exa gap fill
  ↓
Source validation
  ↓
24-hour window
  ↓
URL deduplication
  ↓
Event/entity deduplication
  ↓
Thin-excerpt enrichment
  ↓
Cerebras ranking in batches of 15
  ↓
Priority-aware global ordering
  ↓
80+ gate
  ↓
Article extraction
  ↓
Structured story generation
  ↓
Numeric grounding
  ↓
Claim verification
  ↓
Event-status verification
  ↓
Image selection
  ↓
Telegram Rich Message
  ↓
sendPhoto fallback
  ↓
Persistent state
```

## Final Telegram V1 structure

The visible post deliberately has no section headings such as `Availability` or `What's New`.

```text
Photo

{HOOK}

🎬 {TITLE} ({YEAR})

✦ Platform: ...
✦ Episodes: ...
✦ Language: ...
✦ Status: ...
✦ Release: ...

📖 Short synopsis.

✦ Important fact
✦ Important fact
✦ Important fact

(optional expandable note)

@EntertainmentNewsroom #tag #tag

Source: Publication
```

Only supported fields are shown. Empty or unsupported fields disappear.

### Rich formatting

Python builds the Rich HTML deterministically. The model does not write Markdown or HTML.

- Hook: bold
- Title: bold, large heading
- `Platform`, `Episodes`, `Language`, `Status`, `Release`: bold labels
- Details: `✦`
- Synopsis: blockquote
- Optional spoiler: native `<tg-spoiler>`
- Optional caveat/dub/availability note: expandable `<details>` block
- Source publication name: bold label + clickable publication name

## Image pipeline

### OTT / streaming / Hindi-dub / upcoming OTT priority

1. Official full poster
2. Official alternate poster
3. Official platform/studio artwork
4. Article image
5. Official source logo fallback
6. Source-name fallback

Portrait posters are sent as portrait images with their original aspect ratio preserved. They are never forced into a 16:9 crop or padded into a landscape frame.

**Posters do not receive `@EntertainmentNewsroom` branding.**

Normal editorial photos may receive the channel branding chip.

## Local validation

```bash
python -m py_compile main.py
EXA_API_KEY=dummy CEREBRAS_API_KEY=dummy TELEGRAM_BOT_TOKEN=dummy TELEGRAM_CHANNEL=@EntertainmentNewsroom PYTHONPATH=../teststubs python main.py --self-test
```

## GitHub Actions

The included workflow supports manual execution and hourly scheduled runs from 07:00 through 23:00 Asia/Dhaka.


## Adaptive Pre-Cerebras Filter

V1 uses deterministic Python filtering before any Cerebras ranking call. It blocks obvious non-entertainment material, strong low-value formats, repeated work/event coverage, and sufficiently proven low-value patterns learned from prior ranking results stored in `news_state.json`.

The learning system is conservative: patterns require repeated evidence, old evidence expires, and high-value candidates are not blocked merely because another story in the same broad subject scored low. Source-level learning is applied only after repeated low-score evidence from the same domain.

Each run logs how many candidates were rejected before Cerebras so token-efficiency gains are measurable.


## V1.2 duplicate-protection update

V1.2 adds a final publication-time de-duplication gate in addition to URL, title, queue, and pre-Cerebras event checks. The persistent memory now stores compact publication fingerprints containing the normalized work identity, priority type, event text, and publication time. Different publishers covering the same work and the same development are therefore rejected even when their URLs, headlines, or LLM event keys differ.

A second in-memory reservation gate runs during the publish loop so duplicate stories already present in the same ranked batch cannot both be sent. The GitHub Actions workflow also uses a concurrency group so two scheduled/manual runs cannot publish concurrently against the same repository state.

Telegram transport handling was tightened as well: an ambiguous timeout is never followed automatically by `sendPhoto`, because the first request may already have reached Telegram. The photo fallback is limited to explicit Rich Message/API validation failures.

After a deliberate clean-state reset, `fresh_start_at` prevents the normal rolling discovery window from immediately republishing pre-reset stories.

## Privacy and safety

- Bot tokens and API keys live in GitHub Actions secrets, never in the repository.
- Only public channel posts are published; no reader data is collected.

## Tech stack

| Layer | Technology |
| --- | --- |
| Runtime | GitHub Actions |
| Language | Python |
| Publishing | Telegram Bot API |
| Editorial AI | Cerebras |

## Author

**Sudipto Kumar (Karn)**

[Portfolio](https://sudiptokumar.vercel.app) · [GitHub](https://github.com/SudiptoKumar) · [LinkedIn](https://www.linkedin.com/in/sudipto-kumar) · [Support](https://buymeacoffee.com/sudiptokumar)

## Features

| Feature | What it does |
| --- | --- |
| Discovery | Finds fresh entertainment newsroom stories from trusted sources |
| Editorial ranking | Scores and selects only high-value items |
| Verification | Checks facts and sources before publishing |
| Image cards | Clean photo cards with source branding |
| Scheduling | Runs automatically on GitHub Actions |
| Deduplication | Never repeats the same story |

## How it works

1. **Discover** — collect candidate stories from trusted sources.
2. **Rank** — score relevance, freshness and materiality.
3. **Verify** — check the facts against the source.
4. **Publish** — post the selected stories to Telegram with image cards.

## Setup

Add the required secrets in GitHub Actions settings (bot token, channel and
API keys named in the workflow file), then enable the workflow. Never commit
secret values to the repository.

## Project structure

```text
.github/workflows/   Scheduled publishing workflow
*.py                 Discovery, ranking and publishing code
README.md            This file
```

