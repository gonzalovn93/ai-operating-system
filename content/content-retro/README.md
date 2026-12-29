# ContentRetro

**Type:** Weekly Automated Analysis  
**Skill Domain:** ContentVoice  
**Module:** 05  

## What It Does

Analyzes weekly published content performance across LinkedIn, Instagram, and X — syncing metrics back to the Notion Content database, a longitudinal Content Results tracker, and a formula-protected Google Sheets dashboard to surface what actually resonates.

## How It Works

1. **Multi-channel metrics sync:** Pulls weekly performance across active channels (impressions, watch time, saves, reactions, follower deltas)
2. **Single-cell dashboard updates:** Syncs newly posted rows and follower counts to Notion and Google Sheets while protecting formula columns
3. **Pattern detection:** Identifies correlations between pillar, format, hook structure, and retention/engagement
4. **Recommendations:** Surfaces concrete experiments that feed directly into the next week's ideation and prep cycle

## Design Decisions

- **Why a retrospective, not just a dashboard?** Dashboards show numbers. Retros generate insights. The difference is "Post X got 500 impressions" vs. "Posts with system-building themes consistently outperform career advice posts — consider shifting the mix."
- **Why weekly?** Matches the content creation cycle. Insights from this week's retro directly inform next week's ideation.
- **Feedback loop:** ContentRetro → WeeklyIdeation → ContentPackageGenerator → ContentRetro. The system is designed as a closed loop where performance data improves future content.

## Prompt File

→ [`prompt.md`](./prompt.md)
