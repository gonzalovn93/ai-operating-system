# Agents

High-context copilots with persistent memory, judgment, and defined operating styles — not generic prompts.

## What makes these different

Each agent is a persistent workspace prompt with an explicit *identity* (how it thinks), *operating style* (how it communicates), and *constraints* (what it should NOT do). They retain context across sessions and behave like senior teammates who know your background, goals, and constraints.

The key distinction: these agents *challenge* weak thinking. They're designed as collaborators, not typists.

## Agents

| Agent | Domain | What It Does | Status |
|-------|--------|-------------|--------|
| [PM Copilot](./pm-copilot/) | Product work | PRD review, strategy critique, tradeoff analysis + 38 workflow templates | Active |
| [Personal Branding](./personal-branding/) | Public presence | Website, LinkedIn, content strategy as a coordinated system | Active |
| [Career Strategy](./career-strategy/) | Career decisions | Parallel process management, offer evaluation, negotiation, tradeoff analysis | Archived (2026) |
| [Recruiting Strategist](./recruiting-strategist/) | Job pipeline | Company evaluation, pipeline sequencing, positioning, compensation analysis | Archived (2026) |
| [Positioning Strategist](./positioning-strategist/) | Narrative | Company-specific interview prep, story tailoring, narrative frameworks | Archived (2026) |

## Example

**Input:**
```
"I have offers from Company A ($180K, Series B) and Company B ($155K, FAANG).
Company A wants an answer by Friday. What should I do?"
```

**Career Strategy Agent output:**
- Parallel process analysis: timeline pressure, leverage points, information gaps
- Framework: regret minimization, financial modeling, career trajectory comparison
- Recommended script for requesting a deadline extension from Company A
- Decision matrix with weighted criteria based on your stated goals

The agent knows your career history, risk tolerance, and long-term goals from prior sessions — it doesn't ask for context you've already given.

## How it works

- **High-Context Agents** (5 agent definitions): Persistent instruction files define identity, knowledge base, and constraints. Memory carries across sessions. Each agent folder contains a `prompt.md` with the full system prompt.

## Files

Each agent folder contains:

| File | Purpose |
|------|---------|
| `README.md` | What the agent does and how to use it |
| `prompt.md` | Full system prompt — identity, operating style, constraints |
