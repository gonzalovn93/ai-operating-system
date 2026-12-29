# DailyDigest

**An automated cloud information pipeline that runs every morning at 7:30 PT on GitHub Actions — reading curated feeds, filtering self-promo and clickbait before scoring, and logging a 15-item reading list into my Notion "Estante" (Bookshelf) database, plus an email and a concise WhatsApp summary.**

---

## The Problem

Staying current across AI, search, product strategy, and startups means monitoring dozens of newsletters, RSS feeds, YouTube channels, and Hacker News — every day. That's 100+ items competing for attention before the workday even starts.

The options are: spend 45 minutes scanning everything manually, miss things, or build a system that does it for you.

I built the system.

## How It Works

```
  Curated Sources      4 Fetchers         Quality & Scoring       Output
 ─────────────────   ──────────────     ─────────────────────   ──────────

  RSS feeds (60+) ─→  feedparser   ─┐
  YouTube (12)    ─→  YT Data API  ─┼→  Quality Gate +  →  Diversity  →  AI Summary  →  Estante DB
  Hacker News     ─→  HN API       ─┤   Score (0-100)      Caps          (LLM API)     + Email + WhatsApp
  Gmail (curated) ─→  IMAP / SMTP  ─┘

                  100+ items fetched   →   filtered & scored   →  15 selected  →  summarized  →  published
```

The pipeline runs in **~45 seconds in CI with zero laptop dependency**. By the time I open Notion with coffee, the reading list is already there — and the same briefing has landed in my inbox and on WhatsApp.

## Scoring: How 100+ Items Become 15

Every item first passes a **pre-scoring quality gate** that drops self-promotional ads and demotes clickbait or vendor PR. Surviving items get a relevance score from 0 to 100 based on four factors:

| Factor | Points | What It Rewards |
|--------|--------|----------------|
| Source tier | 10–40 | Tier 1 sources (Stratechery, Lenny's Newsletter, SemiAnalysis) score highest |
| Domain weight | 5–28 | Pinned shelves (Search, Agents, AI Strategy) + daily rotating domains |
| Recency | 0–15 | Published in last few hours > published yesterday |
| Engagement | 0–15 | HN points, community discussion — platform-adjusted and capped |

Then three diversity filters ensure the final 15 aren't all from the same place:

1. **Author cap** — max 1 item per author (no Paul Graham x5)
2. **Platform cap** — max 5 from any single platform (no single-feed domination)
3. **Domain rotation** — pinned core shelves plus rotating topic domains across the week

This mirrors how editorial teams curate — you don't just rank by engagement and call it a day.

## Topic Domains

Content balances pinned core shelves with rotating domains so the digest has both daily signal and weekly breadth:

| Domain | Example Sources |
|--------|----------------|
| Search & Information Retrieval | Search research blogs, IR papers, web ecosystem analyses |
| AI Agents & Strategy | Ethan Mollick, Karpathy, SemiAnalysis, systems engineering blogs |
| PM & Growth | Lenny Rachitsky, Shreyas Doshi, SVPG, Product Compass |
| Startups & Venture | Not Boring, Paul Graham, Acquired, Y Combinator |
| Psychology & Decisions | Farnam Street, Astral Codex Ten, Annie Duke |
| Life Design | Cal Newport, Derek Sivers, Sahil Bloom |
| Sports & Analytics | Front Office Sports, StatsBomb |
| Culture & Film | The Marginalian, Every Frame a Painting |
| Fintech | Matt Levine, Fintech Takes, Net Interest |
| Tech Platforms & Cloud | Platformer, Notion Blog, NVIDIA Blog, cloud engineering blogs |

Monday might lean AI + PM. Wednesday might lean Startups + Psychology. Over a week, everything gets covered.

## AI Summaries

Each of the 15 selected items gets an LLM-generated summary and concise 50-character mobile headline in a consistent format:

> **What happened** — one sentence on the core content.
> **Why it matters** — relevance to a PM / builder.
> **Takeaway** — one actionable question or insight.

This turns "I should read this article later" into "I already know the key point and whether it's worth a deeper dive."

## Newsletter Link Extraction

Curated newsletters like Techpresso bundle 10–20 links into a single email. Instead of treating the whole email as one item, the Gmail fetcher:

1. Extracts individual article links from the email body
2. Filters out tracking, unsubscribe, and image URLs
3. Fetches actual article titles via HTML meta tags
4. Scores each link independently

One email becomes 5 individually scored items competing on merit.

## Cross-Day Deduplication

Sources use a 48-hour lookback window to avoid missing content. Without dedup, the same article would appear two days in a row. The pipeline tracks every published URL and removes items that already appeared in a previous day's digest. The tracking file auto-prunes after 7 days.

## Architecture

```
DailyDigest/
├── .github/workflows/digest.yml     # Daily 07:30 PT cloud schedule
├── main.py                          # Pipeline orchestrator
├── config/
│   ├── sources.json                 # Curated source definitions
│   ├── rotation_schedule.json       # Pinned shelves + domain rotation
│   └── published_urls.json          # Cross-day dedup tracking
├── fetchers/
│   ├── rss_fetcher.py               # 60+ feeds via feedparser
│   ├── youtube_fetcher.py           # 12 channels via YT Data API
│   ├── hackernews_fetcher.py        # Top stories by score
│   ├── gmail_fetcher.py             # IMAP newsletter link extraction
│   └── enrichment.py                # Fetch article titles for extracted links
├── processors/
│   ├── quality_gate.py              # Drops self-promo/ads; demotes clickbait
│   ├── priority_scorer.py           # 0-100 scoring algorithm
│   ├── topic_clusterer.py           # Group related items
│   └── ai_summarizer.py             # Routed LLM API batch summarization
└── publishers/
    ├── notion_publisher.py          # One Estante entry per item
    ├── gmail_sender.py              # SMTP email digest (secondary channel)
    └── whatsapp_sender.py           # Topic-grouped WhatsApp briefing
```

## Output: One Entry Per Item in "Estante"

The digest no longer writes a combined page. Each of the 15 selected items becomes its **own row** in my **Estante** (Bookshelf) database — the place where everything I consume lives. A "Date = Today" view on my Bookshelf page surfaces the day's reading automatically, and the email + WhatsApp channels deliver the same list outside Notion.

Each Estante entry is mapped to the database schema:
- **Title** — the headline / key takeaway. First-party company engineering posts (NVIDIA, Notion, Y Combinator …) are prefixed `Company - Title` so it's obvious at a glance who's presenting
- **Type** — Reading · Video · Article (derived from the source platform)
- **Format** — Youtube video · Podcast · Article · Essay …
- **Domain** — Search · AI Industry · AI Craft · Tech Strategy · Product · Startups · Sports … (15 canonical Estante domains), **classified by the AI from the item's content**, not inherited from the source — so a broad newsletter no longer mis-tags an AI/Tech story
- **Date** — today (drives the "Date = Today" reading surface)
- **Link** — direct URL to the content
- **Author / Speaker** — linked to my Network CRM *only* when the author already exists there; publications and company posts are left unlinked
- **Page body** — Summary, Source, and "why this made the cut"

### One taxonomy everywhere
The Estante Domain options are the single source of truth. The Notion DB, the email, and the PDF all group by the **same** AI-classified domain (`processors/domains.py`), so an item never shows up as "Startups" in the email and "Tech" in the database.

**Key insight** and **Rank** are deliberately left empty — they're reserved for when I manually promote an entry into my Aprendizajes (Learnings) view, so auto-logged reading never pollutes my curated learnings.

## Usage

```bash
python main.py                    # Full run → publish to Notion + channels
python main.py --dry-run          # Preview in terminal without publishing
python main.py --resend           # Replay delivery channels for today's run
```

Scheduled daily at **07:30 PT on GitHub Actions** so the pipeline runs reliably in the cloud whether or not my laptop is open.

## Design Decisions

**Why 4 separate fetchers?** Each source type has different protocols, auth methods, rate limits, and content structures. Separating them makes each independently testable and replaceable — IMAP newsletter parsing and RSS feed ingestion evolve independently.

**Why scoring + diversity caps instead of just "top 15 by engagement"?** Without caps, the digest would be dominated by whatever had the most content that day. Scoring ensures quality; caps ensure breadth. Editorial curation requires both.

**Why domain rotation?** Prevents filter bubble effects. If I only boosted AI every day, I'd never see the Fintech or Sports-Tech content that often sparks the most unexpected connections.

**Why a database instead of a journal page?** Mixing consumption with reflection muddied both. Estante keeps *what I read* structured, filterable, and queryable; the Journaling database stays clean for *what I think*. One row per item means each carries proper Type/Format/Domain tags I can slice later — and promoting a great read into a permanent learning is one manual step.

**Why email + WhatsApp on top of Notion?** Notion is the system of record, but I don't always open it first thing. The email gives a skimmable archive and the WhatsApp nudge (via my "me bot") meets me where I already am in the morning.

## Stack

Python 3.11+ · GitHub Actions (07:30 PT cron) · Multi-model LLM API (via ModelStack) · Notion API (Estante DB + Network relation) · YouTube Data API · Gmail IMAP/SMTP (App Password) · WhatsApp webhook · feedparser · Hacker News Firebase API

---

> Part of [AI Operating System](../../README.md) — an AI-native operating system for product management, career, content, and productivity.
