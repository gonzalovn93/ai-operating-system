# Productivity

Automated daily workflows for information intake, goal tracking, learning capture, and time management — a closed-loop personal operating system.

## Workflows

| Workflow | Trigger | What It Produces | Status |
|----------|---------|------------------|--------|
| [**DailyDigest**](./daily-digest/) | Daily, 8am (automated) | AI-curated briefing from 85+ sources → Notion journal | ✅ Active |
| [**LearningCapture**](./learning-capture/) | `"I learned X from Y"` | Structured insights with metadata → Notion | ✅ Active |
| [**WeeklyReview**](./weekly-review/) | `"Do my weekly review"` | OKR progress + calendar hours + blockers → Notion | ✅ Active |
| [**QuarterlyOKRDesign**](./quarterly-okr-design/) | `"Plan my Q2 OKRs"` | Identity-aligned OKRs with capacity validation → Notion | ✅ Active |
| [**TaskManagement**](./task-management/) | `"Schedule my week"` | Energy-based time blocks → Google Calendar | ✅ Active |
| [**HabitTracking**](./habit-tracking/) | `"Update my initiatives"` | Calendar sync + manual logging → Notion | ✅ Active |
| [**GranolaSync**](./granola-sync/) | `"Sync my Granola notes"` | AI-enhanced meeting notes → routed Notion pages | ✅ Active |
| [**TimeTracking**](./time-tracking/) | `"Time dashboard"` / weekly | Hours-by-category from Calendar → Notion journal | ✅ Active |

## Example

**DailyDigest (runs every morning at 7:30 PT in the cloud on GitHub Actions):**

- Fetches from curated RSS feeds, YouTube channels, Hacker News, and Gmail newsletters (IMAP/SMTP)
- Scores each item 0-100 by relevance to rotating domains (AI Strategy, Search, Agents, PM & Growth, Startups, etc.)
- Clusters related items by topic and filters out self-promo/clickbait before scoring
- Generates concise AI summaries and headlines for top items
- Publishes a formatted digest to Notion and sends a brief morning summary

Total time: ~45 seconds in CI, zero laptop dependency. Replaces 30+ minutes of manual feed scanning.

**WeeklyReview (automated every Sunday):**

- Pulls OKR progress from Notion (auto-resolves quarter via relation properties)
- Fetches Google Calendar events, categorizes by color-code → time allocation table
- Compares actual hours against quarterly initiative targets (career, content, training, personal projects)
- Auto-updates initiative progress in Notion by adding the week's calendar delta
- Prompts for non-calendar OKR inputs
- Publishes a compact insight-first analysis to Notion

## How They Connect

```
DailyDigest (daily)          LearningCapture (on-demand)
  85+ sources → journal        Any insight → Aprendizajes DB
        |                              |
  Information intake              Knowledge base
        |                              |
QuarterlyOKRDesign  <-------  WeeklyReview
  Identity-aligned OKRs          Progress vs pace
        |                              ^
TaskManagement                  HabitTracking
  Calendar time blocks    ->    Initiative progress sync
```

The core workflows form a closed loop: DailyDigest feeds learning, LearningCapture structures it, QuarterlyOKRDesign sets goals, TaskManagement schedules execution, HabitTracking tracks progress, and WeeklyReview identifies gaps. Two more feed the loop: **GranolaSync** captures meeting notes into Notion automatically, and **TimeTracking** measures where the week's hours actually went — the data WeeklyReview holds against targets.

## Stack

Python · Multi-model LLMs · Notion API / MCP · Google Calendar CLI · Granola MCP · YouTube Data API · Gmail IMAP/SMTP · feedparser · GitHub Actions · Windows Task Scheduler
