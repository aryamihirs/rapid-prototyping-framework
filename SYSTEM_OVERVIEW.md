# PM-Led Rapid Prototyping System Overview

## What This Is

This is a **multi-agent AI system** designed for rapid product prototyping by Product Managers. It orchestrates research, product strategy, design, and implementation while maintaining strict synchronization between code and documentation.

**Core Philosophy:** Prototype and docs must ALWAYS stay in sync. Every meaningful change updates both code and documentation automatically.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      CLAUDE.md                              │
│            (Master Control & Router)                        │
│  - Multi-prototype support                                  │
│  - Flexible workflow (user-paced)                           │
│  - Delegation policy                                        │
└──────────────────┬──────────────────────────────────────────┘
                   │
        ┌──────────┴──────────┐
        ▼                     ▼
┌──────────────┐      ┌──────────────┐
│   Agents     │      │   Commands   │
│  (Research,  │      │  (/proto,    │
│   Product,   │      │   /sync,     │
│   Design,    │      │   /exec)     │
│   Builder)   │      │              │
└──────┬───────┘      └──────┬───────┘
       │                     │
       └──────────┬──────────┘
                  ▼
        ┌──────────────────────────────────┐
        │    Multiple Prototypes           │
        │  ┌──────────────┐                │
        │  │ Prototype 1  │◄────┐          │
        │  │   + docs/    │     │          │
        │  └──────────────┘  Sync Loop     │
        │  ┌──────────────┐     │          │
        │  │ Prototype 2  │◄────┤          │
        │  │   + docs/    │     │          │
        │  └──────────────┘     │          │
        │  ┌──────────────┐     │          │
        │  │ Prototype 3  │◄────┘          │
        │  │   + docs/    │                │
        │  └──────────────┘                │
        └──────────────────────────────────┘
                  ▲
                  │
        ┌─────────┴─────────┐
        │   Doc Templates   │
        │  (never modified) │
        └───────────────────┘
```

---

## Directory Structure Explained

### `/` (Root)
- **`CLAUDE.md`**: Master operating instructions for Claude. Defines multi-prototype support, flexible workflow, how to route work to agents, when to use commands, and operating principles.
- **`SYSTEM_OVERVIEW.md`**: This file - high-level system documentation.

### `/templates/`
**Purpose:** Clean documentation templates for creating new prototypes.

- **`PRD.md`**: Template for Product Requirements Document
- **`TDD.md`**: Template for Technical Design Document
- **`EXEC_OVERVIEW.md`**: Template for Executive Overview

**Important:** These templates are NEVER modified. When creating a new prototype, copy these templates to the new prototype's `docs/` folder.

### `/ai-context/`
**Purpose:** Technical and design constraints that govern implementation decisions.

- **`03_STACK_AND_DESIGN.md`**: Defines default tech stack (Next.js, Tailwind, etc.), design guidelines (demo-first), and prototype completion criteria.

**Why it exists:** Ensures all agents follow consistent technical and design patterns without requiring repetition in every prompt.

### `/prototypes/{prototype-name}/` (e.g., `/prototypes/poll-game-prototype/`)
**Purpose:** Self-contained prototype with its own code and documentation.

Each prototype folder contains:

```
{prototype-name}/
├── docs/               ← Prototype-specific docs
│   ├── PRD.md         ← Product truth for THIS prototype
│   ├── TDD.md         ← Technical truth for THIS prototype
│   ├── EXEC_OVERVIEW.md ← Leadership view for THIS prototype
│   └── DESIGN.md      ← (optional) UX specs for THIS prototype
├── (code files)       ← Implementation
├── package.json       ← Dependencies
└── README.md          ← (optional) Setup instructions
```

**Documentation per prototype:**

- **`docs/PRD.md`** (Product Requirements Document)
  - **What:** Problem, target user, user journey, scope, assumptions
  - **Owner:** Product agent updates this
  - **Updated:** After every meaningful product scope change

- **`docs/TDD.md`** (Technical Design Document)
  - **What:** Architecture, components, data flow, mocks, known limitations
  - **Owner:** Builder agent updates this
  - **Updated:** After every implementation change

- **`docs/EXEC_OVERVIEW.md`** (Executive Overview)
  - **What:** Non-technical 1-pager for leadership (what works, what's missing, risks, next milestone)
  - **Owner:** Any agent can update if material change occurs
  - **Updated:** When something matters to leadership

- **`docs/DESIGN.md`** (optional)
  - **What:** Screen flows, UX specifications, component layouts
  - **Owner:** Design agent creates this
  - **Updated:** When UX/screens change

**Hard Rule:** Each prototype's docs describe **what exists NOW** in that prototype, never aspirational future states.

### `/.claude/agents/`
**Purpose:** Agent definitions that Claude automatically routes work to based on intent.

Each agent is a specialized AI subprocess with specific responsibilities:

- **`research.md`**
  - **Trigger:** Market scan, competitors, examples, trends, references
  - **Tools:** WebSearch, WebFetch, Read, Grep, Glob
  - **Output:** Patterns observed, recommendations, "so what for THIS prototype"

- **`product.md`**
  - **Trigger:** Clarifying user, value prop, scope, assumptions, experiments
  - **Tools:** Read, Write, Edit (doc manipulation)
  - **Output:** Updated PRD.md with explicit assumptions

- **`design.md`**
  - **Trigger:** Screens, UX flow, layout, microcopy, demo clarity
  - **Tools:** Read, Write, Edit
  - **Output:** Screen list (max 5), layouts, CTAs, states

- **`builder.md`**
  - **Trigger:** Implementing anything in code or prototype artifacts
  - **Tools:** Read, Write, Edit, Bash
  - **Output:** Code + updated PRD/TDD/EXEC_OVERVIEW + demo instructions

**How Agents Work:**
- You **DO NOT** call agents by name
- Claude reads user intent and automatically invokes the Task tool with the appropriate agent
- Agents execute autonomously and return results
- Multiple agents can run in parallel or sequentially

**Example:**
```
User: "Build a tool that converts meeting notes to Jira tickets"

Claude internally:
1. Routes to Research agent → finds existing tools (Notion, Linear, etc.)
2. Routes to Product agent → defines MVP scope in PRD
3. Routes to Design agent → creates screen flows
4. Routes to Builder agent → implements + updates docs
```

### `/.claude/commands/`
**Purpose:** Reusable workflow orchestrators invoked via slash commands.

- **`/proto`** (Prototype + Sync)
  - **Use:** Build features incrementally and keep docs updated
  - **Flow:** Implement 1-3 files → Update PRD/TDD/EXEC_OVERVIEW → Output what changed + how to demo
  - **When:** Primary command for feature development

- **`/sync-docs`** (Reconcile Docs)
  - **Use:** When docs have drifted from prototype reality
  - **Flow:** Audit prototype → Update all three docs to match current state
  - **When:** After manual code changes or before demos

- **`/exec`** (Update Executive Overview)
  - **Use:** Refresh leadership-facing summary
  - **Flow:** Update EXEC_OVERVIEW.md only (non-technical, outcome-focused)
  - **When:** Before presenting to stakeholders

**How Commands Work:**
- User types `/proto` or Claude invokes internally via SlashCommand tool
- Command expands to full prompt with specific instructions
- Executes workflow and updates documentation

### `/prototype/`
**Purpose:** All code and implementation artifacts live here.

- Contains working prototype (Next.js app, APIs, components, etc.)
- This is what gets demoed
- Must always match what's described in docs/

---

## How It Works: The Sync Loop

### The Hard Rule
**Prototype + Docs must ALWAYS be in sync.**

If they diverge, the system **STOPS** and reconciles before proceeding.

### The Workflow

#### 1. User Provides Intent
```
"I want to build a poll game for Google Meet classes"
```

#### 2. Automatic Routing (via CLAUDE.md)
Claude reads intent and determines which agents to invoke:
- Research agent → Find examples (Kahoot, Mentimeter patterns)
- Product agent → Define scope, assumptions, user journey
- Design agent → Create screen flows
- Builder agent → Implement code

#### 3. Agents Execute
Each agent:
- Reads relevant context (PRD, TDD, stack guidelines)
- Performs specialized work
- Returns deliverables

#### 4. Implementation (Builder Agent)
- Builds smallest demoable increment (1-3 files)
- Implements feature
- **Immediately updates docs:**
  - PRD.md (if scope changed)
  - TDD.md (architecture, data flow, limitations)
  - EXEC_OVERVIEW.md (if material to leadership)

#### 5. Output
Every build ends with:
1. **What changed** (1-3 bullets)
2. **How to demo** (concrete steps)
3. **What we learned** / next question

---

## Multi-Prototype Workflow

### Working with Multiple Prototypes

The system supports multiple prototypes simultaneously. Each prototype is self-contained with its own code and documentation.

**Determining Context:**
1. User mentions specific prototype → Work in that folder
2. User says "create new prototype" → Create new folder from templates
3. Context ambiguous → Ask user which prototype

**Switching Between Prototypes:**
- Agents and commands automatically work within the specified prototype folder
- Documentation updates only affect the current prototype's docs
- You can research for one prototype while building another

**Example Multi-Prototype Session:**
```
User: "Research poll patterns for poll-game-prototype"
→ Research agent works, saves findings

User: "Now create a new prototype for expense tracking"
→ Create prototypes/expense-tracking-prototype/ folder
→ Copy templates to prototypes/expense-tracking-prototype/docs/

User: "Build the dashboard for expense tracking"
→ Builder works in expense-tracking-prototype/
→ Updates expense-tracking-prototype/docs/
```

### Flexible, User-Paced Workflow

**Key Change:** The workflow is NO LONGER rigid (research → product → design → build).

**New Model:**
- User controls pace and order
- Can pause at any point to review/edit docs
- Can request any phase in any order
- Can iterate on any phase before moving forward
- Agents invoked based on immediate intent, not workflow position

**User Controls:**
```
✓ "Research first, then I'll decide"
✓ "Let me edit the PRD before you build"
✓ "Build this now, research later"
✓ "Design 3 screens, pause, then revise screen 2"
✓ "I updated the docs manually, continue from here"
```

**Agent Behavior:**
- Always asks "Continue or pause for review?" after completing work
- Waits for user confirmation before major changes
- Can invoke same agent multiple times
- Reads user-edited docs and continues from there

---

## Key Design Patterns

### 1. Implicit Agent Invocation
**Bad (manual):**
```
User: "Use the research agent to find competitors"
```

**Good (automatic):**
```
User: "What poll tools exist for classrooms?"
Claude: [Automatically routes to research agent]
```

### 2. Small Demoable Increments
- 1-3 files per change
- Always end with working prototype
- Mock aggressively (no premature infrastructure)

### 3. Explicit Assumptions
- Product agent makes assumptions explicit in PRD
- Assumptions have validation criteria
- Track what we're testing vs. what we know

### 4. Speed Over Completeness
- Optimize for learning velocity
- Build for demo, not production
- Defer anything that doesn't change learning outcome

### 5. Documentation Honesty
- Docs describe **what exists**, not what's planned
- "What's missing (by design)" section captures intentional exclusions
- Known limitations are documented, not hidden

---

## Example Workflows

### Workflow 1: New Feature Request

```
User: "Add dark mode toggle"

System:
1. Product agent: Updates PRD with new requirement
2. Design agent: Specifies toggle UI + theme switching UX
3. Builder agent: Implements toggle component + theme context
4. Builder agent: Updates TDD.md (new component documented)
5. Builder agent: Updates EXEC_OVERVIEW.md ("Dark mode now works")
6. Output: "Changed: Added dark mode toggle. Demo: Click moon icon in header. Learned: Users want system preference detection."
```

### Workflow 2: Documentation Drift

```
User: "The docs are out of date"

System:
1. Runs /sync-docs command
2. Reads current prototype code
3. Compares to PRD/TDD/EXEC_OVERVIEW
4. Updates all three docs to match reality
5. Flags any mismatches requiring product decisions
6. Output: "Synced docs. Found 3 undocumented features, 2 removed assumptions."
```

### Workflow 3: Research → Build Pipeline

```
User: "Build a feature like Notion's slash commands"

System:
1. Research agent: Studies Notion, Linear, Obsidian slash command patterns
2. Research agent: Returns key patterns (autocomplete, keyboard nav, etc.)
3. Product agent: Defines MVP scope in PRD (10 commands, no customization)
4. Design agent: Creates command palette UX spec
5. Builder agent: Implements via /proto command
6. Builder agent: Updates all docs
7. Output: Demo-ready slash command system + docs in sync
```

---

## When to Use What

### Use Agents When:
- **Research:** Need external examples, patterns, competitive analysis
- **Product:** Clarifying scope, defining assumptions, shaping user journey
- **Design:** Creating screen flows, UX logic, microcopy
- **Builder:** Implementing code or prototype artifacts

### Use Commands When:
- **`/proto`:** Building any feature or increment
- **`/sync-docs`:** Docs have drifted or before demos
- **`/exec`:** Need to update leadership summary

### Update Docs When:
- **PRD.md:** Scope, assumptions, or user journey changes
- **TDD.md:** Architecture, components, or data flow changes
- **EXEC_OVERVIEW.md:** Something material to leadership happens (new capability, risk, or learning)

---

## System Principles

### 1. Learn Fast, Build Demoable
- Speed > completeness > polish
- Every increment must be demoable
- Mock anything that doesn't change learning

### 2. One Primary Journey at a Time
- Focus on single user flow
- No feature creep during increment
- Finish one thing before starting next

### 3. Docs = Truth
- Prototype and docs never diverge
- Docs updated with every meaningful change
- No aspirational docs (only what exists NOW)

### 4. Explicit > Implicit
- Make assumptions explicit
- Document what's fake/mocked
- State what's out of scope and why

### 5. Demo-Driven Development
- End every increment with demo instructions
- "What changed + how to demo + what we learned"
- Success = can show to users and get feedback

---

## Success Metrics

### Technical
- Prototype runs without errors
- Docs accurately describe current state
- No divergence between code and documentation

### Product
- Can demo end-to-end user journey in <2 minutes
- Learning goal validated (assumptions tested)
- Actionable next step identified

### Process
- 1-3 files changed per increment
- Docs updated within same work session
- Clear "what we learned" after each build

---

## Troubleshooting

### "Docs and code don't match"
→ Run `/sync-docs` to reconcile

### "Not sure what to build next"
→ Check EXEC_OVERVIEW.md → "Next Learning Milestone"

### "Agent didn't get invoked"
→ Check CLAUDE.md delegation policy for intent keywords

### "Prototype broke after change"
→ Builder agent should test before updating docs; if broken, fix first, then sync docs

### "Too much complexity creeping in"
→ Review PRD.md "Out of Scope" section; defer non-essential features

---

## File Ownership Summary

| File | Owner | Update Trigger |
|------|-------|----------------|
| `CLAUDE.md` | System designer | Rare (system behavior changes) |
| `ai-context/03_STACK_AND_DESIGN.md` | System designer | Rare (tech stack or design guidelines change) |
| `docs/PRD.md` | Product agent | Scope, assumptions, or journey changes |
| `docs/TDD.md` | Builder agent | Architecture, components, or flow changes |
| `docs/EXEC_OVERVIEW.md` | Any agent | Material changes to capabilities, risks, or milestones |
| `docs/DESIGN.md` | Design agent | Screen flows or UX changes |
| `prototype/*` | Builder agent | Any code implementation |
| `.claude/agents/*` | System designer | Rare (agent behavior changes) |
| `.claude/commands/*` | System designer | Rare (workflow changes) |

---

## Getting Started

### For New Users

1. **Read this file** to understand system architecture
2. **Read `CLAUDE.md`** to understand operating mode
3. **Check `docs/PRD.md`** to see current product state
4. **Just describe what you want to build** - agents handle the rest

### For Builders

1. **Use `/proto` command** for all feature work
2. **Always update docs** in the same session as code
3. **End with demo instructions** - how to verify it works
4. **State what you learned** - close the learning loop

### For Reviewers

1. **Read `EXEC_OVERVIEW.md`** for high-level status
2. **Check `docs/PRD.md`** for detailed product scope
3. **Verify docs match prototype** by running demo steps
4. **Flag divergence** if code and docs don't align

---

## What Makes This System Work

### 1. Forcing Function: Doc Sync
- Can't proceed if docs diverge
- Every change requires doc update
- Creates automatic documentation discipline

### 2. Specialized Agents
- Each agent has narrow expertise
- No single agent overwhelmed
- Parallelizable work

### 3. Small Increments
- 1-3 files per change
- Fast feedback loops
- Always in demoable state

### 4. Explicit Learning Goals
- Every increment validates assumptions
- "What we learned" closes loop
- Next step always clear

### 5. PM-Led Philosophy
- Optimized for product learning, not engineering perfection
- Mock-first, build-later approach
- Demo-ready beats production-ready

---

## Anti-Patterns to Avoid

❌ **Building without updating docs**
✅ Use `/proto` command which enforces doc updates

❌ **Aspirational documentation**
✅ Docs describe only what exists today

❌ **Large multi-file changes**
✅ 1-3 files per increment, stay demoable

❌ **Manually calling agents by name**
✅ Describe intent, let system route automatically

❌ **Premature infrastructure**
✅ Mock first, add real infra only when learning requires it

❌ **Feature creep within increment**
✅ Finish one user journey before starting next

---

## Summary

This system turns Claude into a **PM-led prototyping studio** that:
- Automatically routes work to specialized agents
- Maintains strict prototype-documentation sync
- Builds in small, demoable increments
- Optimizes for learning velocity over completeness

**Core Loop:**
1. User describes intent
2. Agents execute specialized work
3. Prototype + docs updated together
4. Output: what changed + how to demo + what we learned

**Success = Can demo to users and validate assumptions fast.**
