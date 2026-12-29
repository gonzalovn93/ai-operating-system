# WeeklyIdeation

**Type:** On-Demand Python Pipeline  
**Skill Domain:** ContentVoice  
**Module:** 01  

## What It Does

Generates evidence-backed content ideas and Friday raw-material prep prompts by pulling live calendar, benchmark, and Notion signals, enforcing strict backlog (`≤20` open) and weekly (`≤4` new) caps, and running every candidate through a fail-closed editorial and employer-compliance gate (`CLEAR / HOLD / BLOCK`) before writing to the Notion Content database.

## How It Works

1. **Signal scanning:** Pulls lived-experience triggers from calendar blocks, published performance benchmarks, and curated feeds
2. **Pillar routing:** Maps candidates across 5 active content pillars (Career stories, Product & Growth, Tech & AI, Productivity & Systems, Identity & LatAm)
3. **Cap & compliance gate:** Enforces hard backlog/weekly volume caps so ideas don't pile up unpublished, and fails closed on any editorial or employer-boundary trigger
4. **Friday prep mode:** Populates sharp raw-material interview questions into upcoming Notion rows due within 14 days so drafting always starts from real lived answers
5. **Output:** High-signal, pre-vetted Backlog entries in Notion with every schema column populated

## Design Decisions

- **Why 7 theme-specific prompts?** A single generic "generate ideas" prompt produces repetitive output. Theme-specific prompts (AI, product craft, career, leadership, etc.) produce diverse ideas that map to my content pillars.
- **Why source routing?** Not all sources are relevant to all themes. Routing ensures AI research sources feed AI-themed ideas, product blogs feed product craft ideas, etc.

## Prompt File

→ [`prompt.md`](./prompt.md)
