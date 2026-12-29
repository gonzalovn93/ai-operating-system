# System Architecture

## Overview

The AI Operating System is structured as a 4-layer system, inspired by how product organizations separate strategy from execution. Each layer serves a different type of task, and choosing the right layer for a given problem is itself a design decision.

## The 4-Layer Model

```
┌─────────────────────────────────────────────────────┐
│  Layer 1: High-Context Agents (Persistent Workspaces)│
│  Strategy, judgment, iteration, critique             │
│  ↕ Persistent memory across sessions                │
├─────────────────────────────────────────────────────┤
│  Layer 2: Desktop Context Assistants                │
│  Real-time, interrupt-driven, screen-aware          │
│  ↕ Session-only context                             │
├─────────────────────────────────────────────────────┤
│  Layer 3: Document Assistants                       │
│  Fixed-corpus synthesis, hallucination-free          │
│  ↕ Document-bound context                           │
├─────────────────────────────────────────────────────┤
│  Layer 4: Static Prompts & Templates                │
│  Repeatable, generative, no memory needed           │
│  ↕ Stateless                                        │
└─────────────────────────────────────────────────────┘
```

### Layer 1 — High-Context Agents

**When to use:** Tasks requiring memory of past work, iterative reasoning, judgment, and critique.

These agents live as persistent instruction workspaces with explicit rules and memory. They know my background, goals, constraints, and operating style. They behave like senior PM teammates who have context on everything.

| Agent | Domain | Key Capability |
|-------|--------|---------------|
| Career Strategy Copilot | Career decisions | Parallel process management, negotiation, tradeoff analysis |
| Recruiting Strategist | Job pipeline | Company evaluation, sequencing, risk balancing |
| Personal Branding | Public presence | Website, LinkedIn, content as a coordinated system |
| Positioning Strategist | Narrative | Company-specific interview prep, story tailoring |
| PM Copilot | Product work | PRD review, strategy critique, tradeoff analysis |

**Design decision:** Each agent has an explicit *identity* (how it thinks), *operating style* (how it communicates), and *constraints* (what it should NOT do). This produces dramatically better output than a generic "you are a helpful assistant" prompt.

### Layer 2 — Desktop Context Assistants

**When to use:** Real-time, interrupt-driven tasks during meetings or active work.

These are lightweight, fast, and concise. They see what's on screen and respond in seconds.

Examples:
- "What should I ask next?" (during a networking call)
- "Rewrite this Slack message to sound more senior"
- "Interpret this dashboard — what's the story?"

**Design decision:** These don't need memory. They need speed and contextual awareness. Keeping them separate from Layer 1 agents prevents context pollution.

### Layer 3 — Document Assistants

**When to use:** Tasks involving a fixed corpus — transcripts, PRDs, research docs — where hallucination is unacceptable.

These assistants are grounded in specific documents and will not invent information outside them.

Examples:
- Synthesize 5 interview transcripts into themes
- Extract key decisions from a 30-page PRD
- Cross-reference two competitive analysis docs

**Design decision:** Explicitly restricting the context window to provided documents eliminates the most common failure mode of AI assistants — confidently stating things that aren't in the source material.

### Layer 4 — Static Prompts & Templates

**When to use:** Repeatable, generative tasks that don't require memory or judgment.

These are clean, structured, copy-paste-ready. They produce consistent output every time.

Examples:
- Write a PRD from a brief
- Generate OKRs for a quarter
- Draft a "Why this company?" answer
- Create user stories from requirements

**Design decision:** Not everything needs to be an agent. If the task is repeatable and doesn't benefit from memory, a well-crafted prompt template is simpler, faster, and more reliable.

---

## Choosing the Right Layer

The decision rule is simple:

```
Does this task need memory, judgment, or iteration?
├── Yes → Layer 1 (Agent)
│
├── No → Does it need real-time screen context?
│   ├── Yes → Layer 2 (Desktop)
│   └── No → Is it grounded in specific documents?
│       ├── Yes → Layer 3 (Document)
│       └── No → Layer 4 (Static Prompt)
```

**Common mistake:** Over-agentifying. Most people default to building agents when a static prompt would work better. Agents add complexity (memory management, identity drift, context window limits). Only use them when the task genuinely benefits from persistence and judgment.

---

## Skill Domain Architecture

Each of the 5 skill domains follows a consistent internal structure:

```
skill-name/
├── SKILL.md              # Chat routing — maps triggers to workflows
├── Workflows/            # Workflow definitions (markdown or Python)
├── Tools/                # Python utilities (API clients, helpers)
├── config/               # Configuration files
├── LEARNINGS.md          # Accumulated patterns from execution
└── execution_log.json    # Structured execution history
```

### SKILL.md — The Router

Every skill has a `SKILL.md` file that the agent runtime reads at session start. It defines:
- What natural language triggers map to which workflow
- What context the skill needs to operate
- What databases it reads from and writes to
- What the expected output format is

This is the UX layer of the system. It's what makes a local coding/agent CLI feel like a specialized operating system rather than a general chatbot.

### LEARNINGS.md — The Memory

Each skill accumulates a `LEARNINGS.md` file — real patterns discovered through execution:
- API quirks and workarounds
- Prompt patterns that produce better output
- Edge cases and failure modes
- Performance benchmarks

This file is read by the skill on every execution, so the system genuinely improves over time.

### Global Constitution + On-Demand Memory (`MEMORY.md` & `AGENTS.md`)

Instead of loading every database schema, project history, and deploy rule into every session, context is split across three tiers:

1. **Always-on Global Constitution:** Compact cross-cutting invariants only (working style, safety boundaries, compliance guardrails, and pointers to deep references).
2. **Per-Workspace `AGENTS.md`:** Repo- or domain-specific build commands, deploy traps, and production invariants loaded only inside that workspace.
3. **On-Demand Reference Index (`memory/INDEX.md`):** Database schemas, color mappings, and historical notes read only when a task actually touches that domain.

### Harness Governance & Periodic Ablation (2027 Pattern)

Agent harnesses accumulate silent overhead over time — duplicated rules, overlapping skills, stale memory notes, and unused plugins that overflow prompt budgets and evict core tools. Running periodic harness ablations keeps the system fast and predictable:

- **Global vs. Workspace-Scoped Skills:** Keep daily cross-domain workflows global; scope single-project or domain-only toolkits (such as a 38-framework PM toolkit or a publication-specific content machine) to `.agents/skills/` inside their owning workspace.
- **Consolidate Narrow Overlapping Skills:** Merge small sub-format skills into their parent domain skill (e.g., short-form scripts inside the video editor skill; visual utilities under one brand-visuals skill) so trigger routing stays unambiguous.
- **Prune Always-On Context:** Move static lookup tables (database schemas, color tables, per-repo deploy guards) out of global always-on rules into on-demand skills and per-repo `AGENTS.md` files, and archive retired memory notes instead of letting them compete with current rules.

---

## Data Flow

```
User Command (natural language)
        │
        ▼
   SKILL.md Router
        │
        ├──→ Python Workflow (automated)
        │         │
        │         ├──→ External APIs (feeds, analytics, calendars)
        │         ├──→ LLM APIs (analysis, generation, summarization)
        │         ├──→ Notion API / MCP (read/write databases)
        │         └──→ Google Workspace (Drive, Calendar, Sheets)
        │
        └──→ Agent/Prompt (conversational)
                  │
                  ├──→ LLM Reasoning (critique, synthesis)
                  └──→ Notion / Local Memory (context retrieval)
        │
        ▼
   Output (Notion page, PDF, Google Doc, terminal)
        │
        ▼
   LEARNINGS.md (patterns captured for next run)
```

---

## Integration Map

```
                    ┌────────────────┐
                    │ Agentic Runtime│
                    │  (CLI + MCPs)  │
                    └───────┬────────┘
                            │
              ┌─────────────┼─────────────┐
              │             │             │
     ┌────────▼───┐  ┌──────▼────┐  ┌────▼──────┐
     │ Multi-Model│  │  Notion   │  │  Google   │
     │   LLMs     │  │ API / MCP │  │ Workspace │
     │            │  │           │  │           │
     │ • Text     │  │ • 9 DBs   │  │ • Drive   │
     │ • Analysis │  │ • Pages   │  │ • Calendar│
     │ • Vision   │  │ • Journal │  │ • Sheets  │
     └────────────┘  └───────────┘  └───────────┘
```

---

## Why This Architecture?

### Why not just use a standard web chatbot?

Chat interfaces are stateless. Every conversation starts from zero. This system has persistent memory (`MEMORY.md`, `LEARNINGS.md`), structured dispatch (`SKILL.md` routing), and automated pipelines (scheduled Python & CI workflows). The difference is the same as between using Google Sheets manually vs. building a data pipeline.

### Why a local agentic CLI runtime?

Operating in a terminal environment with local file system access and MCP servers means the agent can:
- Read and write local files (configs, outputs, logs)
- Execute Python scripts and headless verifications
- Interact with APIs and MCP servers directly
- Maintain persistent instruction files that load automatically

This makes it uniquely suited for building a system that bridges conversational AI and automated infrastructure.

### Why Notion as the database?

Notion's API is flexible enough to serve as a lightweight database for structured data (tasks, contacts, applications, content) while also being a UI I actually use daily. The same data that powers automated workflows is visible in my Notion workspace — no separate dashboard needed.

### Why separate skills instead of one mega-prompt?

Context window management. A single prompt with all 48+ workflows would be massive, slow, and fragile. Separate skills with their own SKILL.md routers mean the agent only loads the context relevant to the current task. This is the same principle behind microservices: bounded contexts, clear interfaces, independent scaling.

---

## Key Implementation Patterns

### Calendar as accountability layer

Google Calendar events are color-coded by category (10 categories across career, content, health, personal, and life ops). The WeeklyReview workflow pulls actual hours from the calendar, compares against OKR initiative targets, auto-updates Notion with the delta, and flags deficits. The calendar isn't just scheduling — it's the source of truth for time allocation.

### Notion relation filters

Notion's `Trimestre` (quarter) property is a relation, not a select. Filtering requires `relation: {contains: page_id}` with a hardcoded quarter-to-page-ID mapping. The `Pilar` (pillar) property is a nested rollup that resolves through a `Rutas` relation. These aren't documented in Notion's API docs — they were discovered through debugging.

### Self-improving execution loop

Every skill reads `LEARNINGS.md` before execution and writes to it after. This captures API quirks, prompt improvements, edge cases, and performance benchmarks. The system accumulates operational knowledge that prevents repeated mistakes and surfaces optimization opportunities.
