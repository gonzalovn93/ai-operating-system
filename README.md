# AI Operating System

**I don't use AI as a chatbot. I use it as infrastructure.**

An agentic operating system layer that turns natural language into structured workflows — across productivity, content, product, and model governance (plus an archived 2026 career-search case study). Built on local skill routers, Notion, Google Workspace, GitHub Actions, and scheduled automations.

```
┌─────────────────────────────────────────────────────────────┐
│                    Chat Routing Layer                        │
│         Natural language → Skill dispatch (SKILL.md)        │
├──────────┬──────────┬──────────┬──────────┬─────────────────┤
│ Learning │ Content  │ Career   │    PM    │     Agents      │
│Productiv.│  Voice   │   OS     │ Toolkit  │  (High-Context) │
├──────────┼──────────┼──────────┼──────────┼─────────────────┤
│ 8 flows  │ 6 modules│ 5 flows  │38 flows  │  5 copilots     │
│ Digest   │ Ideation │ Hunt     │ PRDs     │  PM Copilot     │
│ Learning │ Posts    │ Scout    │ OKRs     │  Branding       │
│ Reviews  │ Retro    │ Blitz    │ Analysis │  Career (arch.) │
│ Granola  │ Editor   │ Nurture  │ Cases    │  Recruiting     │
│ Tasks    │ Thumbs   │ Signals  │          │  Positioning    │
│ Habits   │ Byte     │          │          │                 │
├──────────┴──────────┴──────────┴──────────┴─────────────────┤
│               Model Selection Layer (ModelStack)             │
│      Best model per task · drift scanner · monthly refresh   │
├─────────────────────────────────────────────────────────────┤
│                     Notion Databases (9)                     │
│    Tasks · Learnings · Journal · Content · Applications     │
│           Companies · Network · Key Results · Habits        │
├─────────────────────────────────────────────────────────────┤
│                   Persistent Memory Layer                    │
│       MEMORY.md · LEARNINGS.md · execution_log.json         │
└─────────────────────────────────────────────────────────────┘
```

**54+ workflows · 9 Notion databases · 6 domains · 5 agents · 3 daily-use automations**

---

## Why This Exists

Most AI usage is stateless — every conversation starts from zero. This system has persistent memory, structured dispatch, and automated pipelines.

You describe *how you work* in plain text files. Your computer works that way from then on.

The result: an operating system layer on top of tools you already have (Notion, Google Calendar, LinkedIn) — not a new app to learn.

---

## Architecture

Six domains, each with its own workflows, databases, and instruction files. A chat routing layer connects them so everything runs from a single agentic workspace session.

> [Full architecture deep dive →](./ARCHITECTURE.md)

---

## What's Inside

| Domain | What it covers | Key workflows | Status |
|--------|---------------|---------------|--------|
| [**Productivity**](./productivity) | Cloud daily digests, learning capture, meeting-note sync, weekly OKR & time reviews | DailyDigest, GranolaSync, TimeTracking, WeeklyReview | Active (8) |
| [**Content**](./content) | Voice-driven posts, ideation, weekly analytics retro, video editing, thumbnails, short-form scripts | WeeklyIdeation, ContentRetro, ContentEditor, VideoThumbnailGenerator, Byte | Active (6) |
| [**Product**](./product) | PRDs, OKRs, case studies, competitive analysis, board decks | 38 PM workflows via PMToolkit | Active (38) |
| [**Models**](./models) | Which model runs which job — picked deliberately, audited monthly | Pick, Audit, Refresh, Decide · [open source](https://github.com/gonzalovn93/model-stack) | Active (4) |
| [**Agents**](./agents) | High-context copilots with persistent memory and judgment | PM Copilot, Personal Branding (+ archived 2026 career prompts) | Active / Archived (5) |
| [**Career**](./career) | 2026 post-MBA job-search engine: sourcing, networking, nurture, tailored applications | JobHunter, NetworkingScout, ApplicationBlitz, RelationshipNurture, HiringSignals | Archived (2026 Case Study) |

### Agents

These aren't generic prompts — they're high-context agent workspaces with persistent identity, operating style, and constraints. They behave like senior teammates who have context on everything.

| Agent | What It Does | Status |
|-------|-------------|--------|
| [PM Copilot](./agents/pm-copilot/) | Product thinking partner — PRD review, tradeoff analysis, strategy critique | Active |
| [Personal Branding](./agents/personal-branding/) | Website, LinkedIn, and content as a coordinated system | Active |
| [Career Strategy](./agents/career-strategy/) | Parallel process management, offer evaluation, decision framing | Archived (2026) |
| [Recruiting Strategist](./agents/recruiting-strategist/) | Company targeting, pipeline sequencing, risk-balanced strategy | Archived (2026) |
| [Positioning Strategist](./agents/positioning-strategist/) | Interview narratives, company-specific story tailoring | Archived (2026) |

---

## How I Actually Use This

The three automations I run consistently:

- **Every morning (cloud):** DailyDigest runs on GitHub Actions, aggregating curated RSS, YouTube, Hacker News, and newsletter feeds, scoring and clustering them by relevance, generating AI summaries, and publishing a curated briefing to Notion so I scan signal over coffee instead of scrolling feeds.

- **Every Sunday (automated):** WeeklyReview and WeeklyOps pull OKR and habit progress from Notion, categorize Google Calendar time blocks by color, compute hour deltas against quarterly targets, and write focused briefs for the week ahead.

- **Every week (on demand + Monday sync):** Content workflows turn lived experience into platform-native drafts (checked against strict voice and editorial rules), preflight and quality-gate short-form videos, generate branded 1920×1080 thumbnails, and sync weekly performance metrics back to Notion and Google Sheets.

Additional workflows activate on demand:

- `"I learned X from Y"` — LearningCapture logs structured takeaways to Notion with zero friction.
- `"Sync my Granola notes"` — GranolaSync turns meeting transcripts into structured Notion toggles.
- `"Write a PRD for X"` — PMToolkit generates any of 38 PM documents and saves to Google Drive.
- `"Audit my models"` — ModelStack scans projects for stale or deprecated model IDs against monthly benchmarks.
- `"Generate a thumbnail for my video"` — VideoThumbnailGenerator composites a face frame, screen frame, and hook into a consistent 1920×1080 layout.

I don't juggle 5 disconnected tools — I open my workspace and dispatch structured workflows in plain language.

---

## Design Principles

1. **Skills have roles, not just prompts.** Each agent has a defined identity, operating style, failure modes, and constraints — not a generic "you are a helpful assistant."

2. **Context is architecture.** What an agent knows permanently (via `MEMORY.md`) vs. per-session changes how it reasons. Designing this boundary is a product decision.

3. **Systems over one-shots.** Every workflow runs repeatedly and improves over time through accumulated `LEARNINGS.md` files.

4. **Opinionated by default.** Agents challenge weak thinking rather than just execute. I want a collaborator, not a typist.

5. **Learnings are infrastructure.** Every skill logs patterns from execution — API quirks, prompt improvements, edge cases. The system gets smarter as it operates.

6. **Chat routing is UX.** Natural language maps to structured dispatch via `SKILL.md` files. This is the difference between using AI and operating an AI system.

---

## Technical Stack

| Component | Technology |
|-----------|-----------|
| AI Layer | Multi-model LLMs (routed per task tier via ModelStack) |
| Visuals / Video Tooling | Pillow (PIL) + ffmpeg + headless HTML-to-PNG/PDF |
| Runtime | Local agentic CLI + Python 3.11+ |
| Database | Notion API / MCP (9 interconnected databases) |
| Document & Calendar Output | Google Workspace (Calendar, Drive, Sheets, Slides), reportlab (PDF) |
| Scheduling | GitHub Actions (cloud daily jobs) + Windows Task Scheduler (local weekly jobs) |
| Content Tracking | Analytics exports + automated Notion & Google Sheets sync |

---

## Technical Learnings

Real patterns discovered through building and operating the system:

- **Notion SDK limitations:** The `notion-client` Python package lacks `databases.query()`. All skills use raw `httpx` requests instead. If you're building Notion integrations in Python, skip the SDK.
- **Notion property naming:** Title properties aren't always `Name`. Always verify the actual property name in the schema — this silently breaks queries.
- **Notion relation filters:** `Trimestre` (quarter) is a relation property, not a select. Filtering requires `relation: {contains: page_id}`, not `select: {equals: "Q2"}`.
- **Google Calendar re-auth:** OAuth tokens expire. The CalendarClient needs to handle token refresh and re-auth gracefully — delete the token file and re-run to trigger browser OAuth.
- **Scheduled tasks on laptops:** Windows Task Scheduler requires `DisallowStartIfOnBatteries=false` and `StartWhenAvailable=true`, or tasks silently fail on battery power.
- **URL-encoded OAuth tokens:** Some flows return encoded tokens. Always decode with `urllib.parse.unquote()`.
- **Calendar as source of truth:** Color-coded calendar events map to OKR categories. Weekly reviews pull actual hours from Google Calendar and compare against initiative targets — the calendar is the accountability layer.
- **Context-budget ablation:** Plugin and skill sprawl silently evicts core skills from prompt budgets. Keeping always-on rules minimal (pointers instead of verbatim lookup tables), scoping domain-only skills to workspace `.agents/skills/`, and periodically archiving retired memory notes prevents drift and context bloat.

---

## Setup

```bash
# Clone the repo
git clone https://github.com/gonzalovn93/ai-operating-system.git

# Configure environment variables (reference template)
cp .env.example .env
```

**Core integrations (`.env.example`):** `LLM_API_KEY` (routed per task tier via ModelStack), `NOTION_API_KEY`, Google Workspace credentials (Calendar, Drive, Sheets).

**Optional:** `GMAIL_APP_PASSWORD` (DailyDigest IMAP/SMTP intake & morning briefing), `IMAGE_API_KEY` (visual generation).

> **Note:** This repo contains the system architecture, skill definitions, and workflow documentation. Some workflows reference private Notion databases and API configurations — you'll need to set up your own. The architecture and patterns are fully portable.

---

## About

I'm **Gonzalo Vasquez** — Product Manager at Google (Search), previously PM across consumer tech, ads, and fintech (Rappi, Intuit). Berkeley Haas MBA '26, and former co-founder of GOPLAI (2024–2026).

Notion power user — 9 interconnected databases (Tasks, Learnings, Journal, Content, Applications, Companies, Network, Key Results, Habits) form the persistent layer this system runs on. Every workflow reads from and writes to Notion via the API/MCP.

*The opinions and personal workflows documented here are my own, not those of my employer.*

[Website](https://gonzavasquez.vercel.app) · [LinkedIn](https://linkedin.com/in/gonzalov93)

---

## License

MIT
