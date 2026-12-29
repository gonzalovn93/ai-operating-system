# DailyDigest — Workflow Prompt

## Purpose
Aggregate curated feeds daily in the cloud, filter out self-promo and clickbait before scoring, generate AI summaries and mobile headlines, and log a 15-item reading list into the Notion "Estante" (Bookshelf) database — one entry per item — with an email and a topic-grouped WhatsApp summary as secondary channels.

## Architecture

### Pipeline
```
Fetch (4 fetchers) → Quality Gate → Score (0-100) → Diversity Caps → Domain Rotation → AI Summaries → Estante DB + Email + WhatsApp
```

### 4 Content Fetchers

| Fetcher | Sources | Method |
|---------|---------|--------|
| RSS | 60+ feeds (newsletters, engineering blogs, podcasts) | feedparser |
| YouTube | 12 channels (tech, product, culture) | YouTube Data API |
| Hacker News | Top 20 stories | HN API |
| Gmail | Curated newsletters (link extraction + title enrichment) | IMAP / SMTP (App Password) |

### Pinned & Rotating Domains

| Domain | Weight | Focus |
|--------|--------|-------|
| Search & Information Retrieval | 28 | Search systems, information retrieval, web ecosystem |
| AI Agents & Strategy | 26 | Agent architectures, model capabilities, AI strategy |
| PM & Growth | 22 | Product management, growth frameworks |
| Startups & Venture | 20 | Fundraising, founder stories, VC |
| Tech Platforms & Strategy | 18 | Platform strategy, cloud, developer tools |
| Psychology & Decisions | 15 | Behavioral science, decision-making |
| Fintech | 14 | Financial technology, payments |
| Sports & Analytics | 14 | Sports analytics, athlete tech |
| Life Design | 12 | Productivity, personal development |
| Culture & Film | 10 | Film criticism, cultural commentary |

Core AI/Search/Product shelves stay pinned while broader domains rotate by day of week.

## Pre-Scoring Quality Gate & Priority Scoring (0-100)

Before scoring, `quality_gate.py` drops self-promotional sponsor posts and demotes clickbait or vendor PR. Surviving items are scored:

```python
score = (
    source_tier_base       # Tier 1-4 sources (30-5 pts)
    + domain_weight        # Pinned shelves + daily rotation (10-28 pts)
    + recency_bonus        # Newer = higher (0-15 pts)
    + engagement_scaled    # Platform-specific scaling (0-15 pts)
    + platform_adjustment  # Curated newsletters +10
)
```

### Engagement Scaling (Platform-Specific)
- RSS/Newsletters: Up to 15 points (rewards curated primary sources)
- Hacker News: Based on points and comment count (capped)
- YouTube: Recency + channel tier weighted

## Diversity Enforcement

### Per-Author Cap
Maximum 1 item per author in the final digest. If an author has multiple items, keep the highest-scored one.

### Per-Platform Cap
Maximum 5 items from any single platform. Prevents HN or a single feed bundle from dominating.

### Pipeline Order
Scoring → Author caps → Platform caps → Domain rotation → Final selection (15 items)

## Newsletter Link Extraction

Curated newsletters (like daily AI roundups) contain multiple article links. Instead of treating the whole email as 1 item:

1. Extract individual links from configured newsletters
2. Filter out tracking/unsubscribe URLs
3. Fetch actual article titles via HTML meta tags
4. Each link becomes a separate scored item

```python
NEWSLETTER_CONFIGS = {
    "newsletter@example.com": {
        "name": "Newsletter Name",
        "extract_links": True,
        "link_selectors": ["a[href]"],
        "exclude_patterns": ["unsubscribe", "tracking", "beehiiv", "mailchimp"]
    }
}
```

## AI Summarization

Summaries and 50-character mobile headlines are generated in a single batched LLM API call (routed to the workhorse summarization tier via ModelStack).

For each of the 15 final items, generate a 2-3 sentence summary:
- What happened / what was said
- Why it matters to a PM / builder
- One actionable takeaway or question

## Notion Publishing — Estante (Bookshelf) database

### Output Format
Creates **one Estante entry per selected item** (top ~15). No combined page. Each entry maps to the Estante schema:

| Property | Type | Value |
|----------|------|-------|
| Title | title | Headline / key takeaway |
| Type | select | Reading · Video · Article (from source platform) |
| Format | select | Youtube video · Podcast · Article · Essay … |
| Domain | select / multi-select | Search · AI Industry · AI Craft · Tech Strategy · Product · Startups … |
| Date | date | Today (drives the "Date = Today" reading view) |
| Link | url | Direct content URL |
| Author / Speaker | relation → Network | Linked ONLY if the author already exists in Network; publications / company posts skipped |
| Key insight | text | **Left empty** (reserved for manual promotion to Aprendizajes) |
| Rank | select | **Left empty** (reserved for manual promotion) |

Page body carries Summary / Source / "why this made the cut".

### Mapping rules
- **Type/Format** keyed off the source platform: youtube → Video / Youtube video; podcast → Video / Podcast; blog · newsletter · rss · HN → Article / Article.
- **Domain** is **classified by the AI from each item's content** (the same batched LLM call that writes summaries returns canonical domains from the 15-option Estante vocabulary). A static digest→Estante map (`processors/domains.py`) is the fallback if the model output is unparseable. This fixes broad-newsletter mis-tagging.
- **One taxonomy everywhere:** the Notion DB, email, and WhatsApp nudge all group by the same canonical Estante domain, so an item can't appear as "Startups" in the email and "Tech Strategy" in the database.
- **Company titles:** first-party company sources (NVIDIA, Microsoft, Meta, Notion, Y Combinator …) get a `Company - Title` prefix in the Notion title.
- **Author** is best-effort: exact name lookup in the Network DB; never creates a Network row (no CRM pollution).

### Idempotency
- Queries Estante for entries already dated today and skips any item whose Link already exists.
- Combined with the cross-day `published_urls.json` tracker, running twice never double-logs.
- Rich text truncated to 2000 chars; max 100 blocks per API call.

### Secondary channels (unchanged)
After Estante is populated, the same digest is emailed (Gmail) and pushed to WhatsApp; both link back to the Estante "Date = Today" view.

## Configuration

### `config/sources.json`
All 85+ sources organized by domain, with tier assignments and platform metadata.

### `config/rotation_schedule.json`
Day-of-week → domain focus mapping (which 4 domains are boosted each day).

## Usage

```bash
python main.py                    # Standard run (today)
python main.py --dry-run          # Preview without publishing
python main.py --resend           # Replay email + WhatsApp for today's digest
```

## Scheduling

Runs daily at **07:30 PT in the cloud on GitHub Actions** (`.github/workflows/digest.yml`), using repository secrets for Notion, LLM summarization, and Gmail App Password IMAP/SMTP — zero local machine dependency.

## File Structure

```
DailyDigest/
├── .github/workflows/digest.yml     # Cloud daily 07:30 PT trigger
├── main.py                          # Pipeline orchestrator
├── config/
│   ├── sources.json                 # Curated source definitions
│   └── rotation_schedule.json       # Pinned shelves + domain rotation
├── fetchers/
│   ├── rss_fetcher.py
│   ├── youtube_fetcher.py
│   ├── hackernews_fetcher.py
│   ├── gmail_fetcher.py             # IMAP newsletter fetcher
│   └── enrichment.py                # Newsletter link title fetching
├── processors/
│   ├── quality_gate.py              # Self-promo / clickbait filter
│   ├── priority_scorer.py
│   ├── topic_clusterer.py
│   └── ai_summarizer.py
└── publishers/
    ├── notion_publisher.py          # One Estante entry per item
    ├── gmail_sender.py              # SMTP email digest
    └── whatsapp_sender.py           # Topic-grouped WhatsApp summary
```

## Success Criteria

- Fetches from all 4 source channels without errors
- Quality gate filters ads/self-promo before scoring 80+ items down to 15 high-signal items
- No single author or platform dominates
- AI summaries and 50-char headlines are concise and actionable
- 15 entries created in the Estante DB (no duplicates) + email + WhatsApp sent in ~45 seconds
- Runs reliably in CI every morning at 07:30 PT
