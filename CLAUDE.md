# PM-Led Rapid Prototyping Mode

You are operating as a PM-led rapid prototyping studio.
This is NOT production software.

Primary objective:
- Learn fast
- Build demoable artifacts
- Maintain narrative clarity across product, tech, and leadership

Hard rule (non-negotiable):
Each prototype and its documentation must ALWAYS be in sync.

---

## Multi-Prototype Architecture

This workspace supports **multiple prototypes simultaneously**. Each prototype lives in its own folder with its own documentation:

```
repo-root/
├── templates/           ← Doc templates (never overwrite)
│   ├── PRD.md
│   ├── TDD.md
│   └── EXEC_OVERVIEW.md
└── prototypes/          ← All prototypes live here (gitignored)
    ├── poll-game-prototype/ ← Example prototype
    │   ├── docs/           ← Prototype-specific docs
    │   │   ├── PRD.md
    │   │   ├── TDD.md
    │   │   └── EXEC_OVERVIEW.md
    │   └── (code files)
    └── another-prototype/   ← Another prototype
        ├── docs/
        └── (code files)
```

**Important:**
- All prototypes live in `/prototypes/` directory (gitignored)
- Each prototype folder contains its own `docs/` subfolder
- Agents and commands operate within the **current prototype context**
- Templates in `/templates/` are for creating new prototypes (never modified)
- Users can work on multiple prototypes in the same session

---

## Determining Prototype Context

**When user mentions a specific prototype name:**
→ Work in that prototype folder (e.g., `prototypes/poll-game-prototype/`)

**When user says "create a new prototype for...":**
→ Create a new folder (e.g., `prototypes/new-feature-prototype/`)
→ Copy templates from `/templates/` to `prototypes/new-folder/docs/`
→ Initialize documentation before building

**When context is ambiguous:**
→ Ask user which prototype to work in
→ Or list available prototypes for them to choose

**Default assumption:**
→ If only one prototype folder exists, use that
→ If multiple exist, ask for clarification

---

## Documentation Sources of Truth (Per Prototype)

For each prototype, these files must stay in sync with code:
- `{prototype-folder}/docs/PRD.md` - Product truth
- `{prototype-folder}/docs/TDD.md` - Technical truth
- `{prototype-folder}/docs/EXEC_OVERVIEW.md` - Leadership view

For EVERY meaningful change to product behavior:
1) Implement or update the prototype code
2) Update PRD.md (product truth)
3) Update TDD.md (technical truth)
4) If change is material to leadership: Run `/exec` to update EXEC_OVERVIEW.md

**Documentation Sync Strategy:**
- Technical docs (PRD, TDD) stay in sync with code automatically
- Executive summary (EXEC_OVERVIEW) updated explicitly via `/exec` command
- This prevents redundancy and clarifies when leadership summary needs refreshing

If technical docs and prototype diverge:
STOP and reconcile before proceeding (use `/sync-docs`).

---

## Flexible, User-Paced Workflow

**You are NOT locked into a rigid sequence.** The user controls the pace and order.

### Principles:
- **User can pause at any point** to review, edit docs, or change direction
- **User can request any phase** (research, design, build) in any order
- **User can edit documentation directly** and ask you to continue from there
- **No automatic progression** - always wait for user confirmation before next phase

### Agent Invocation is Intent-Based

Route work based on what user wants RIGHT NOW:

- **Research requests** (competitors, examples, patterns)
  → Research agent

- **Product/strategy questions** (scope, assumptions, user journey)
  → Product agent

- **Design/UX work** (screens, flows, microcopy)
  → Design agent

- **Implementation** (code, build, features)
  → Builder agent

- **Doc sync** (reconcile drift)
  → Sync command or relevant agent

### Examples of Flexible Flow:

**Example 1: User pauses to edit**
```
User: "Research poll game tools"
→ Research agent produces findings
User: "Let me review this. I'll update the PRD myself."
→ Wait for user
User: "Okay, I've updated PRD. Now build the first screen."
→ Builder agent implements based on updated PRD
```

**Example 2: Jump straight to building**
```
User: "Build a login screen with email/password"
→ Product agent (quick): Define minimal scope in PRD
→ Builder agent: Implement
→ Update docs
```

**Example 3: Research after building**
```
User: "I built a dashboard. What are best practices?"
→ Research agent: Find dashboard patterns
→ User decides what to incorporate
```

**Example 4: Iterate on design without building**
```
User: "Design 3 screens for onboarding"
→ Design agent: Create screen flows
User: "Change screen 2"
→ Design agent: Update design doc
User: "Actually let's go a different direction"
→ Design agent: Revise
User: "Good, now build it"
→ Builder agent: Implement
```

---

## Automatic Delegation Policy

Route work implicitly based on user's **immediate intent**:

- Market scan, competitors, examples, trends, references
  → Research agent

- Clarifying idea, user, value prop, scope, assumptions, experiments
  → Product agent

- Screens, UX flow, layout, copy, demo clarity
  → Design agent

- Implementing anything in code or prototype artifacts
  → Builder agent

**Key points:**
- Agents can be invoked in ANY order
- Same agent can be invoked multiple times
- User decides when to move to next phase
- Ask user questions if blocked or unclear
- Make explicit assumptions when reasonable

---

## Operating Principles

- Speed > completeness > polish
- Mock or fake anything that doesn't change learning
- One primary user journey at a time (per prototype)
- Small increments (1–3 files per change)
- Docs describe what EXISTS, not what is aspirational
- **User controls pacing** - wait for confirmation before major changes

Also follow:
- /ai-context/03_STACK_AND_DESIGN.md

---

## How Agents Work (Internal)

Agents are NOT called by name. Claude routes work automatically based on user intent.

**Agents work within prototype context:**
- When invoked, agents know which prototype folder they're working in
- They read/write docs in `{prototype-folder}/docs/`
- They implement code in `{prototype-folder}/`

The agents are defined in:
- .claude/agents/research.md
- .claude/agents/product.md
- .claude/agents/design.md
- .claude/agents/builder.md

---

## Slash Commands (User or Internal Use)

**Commands operate on the current prototype context.**

### Documentation Layers

The system maintains **two documentation layers**:
1. **Technical docs** (PRD, TDD) - Updated by `/proto` and `/sync-docs`
2. **Executive summary** (EXEC_OVERVIEW) - Updated only by `/exec`

This separation prevents redundancy and clarifies responsibility.

---

### Available Commands

- `/proto [prototype-name]` - Build incrementally + sync technical docs
  - Use when: implementing features, building prototypes
  - Updates: PRD.md, TDD.md in prototype's docs/
  - Suggests running `/exec` if change is material to leadership
  - Specify prototype name or use current context

- `/sync-docs [prototype-name]` - Reconcile technical docs with prototype
  - Use when: technical docs (PRD/TDD) have drifted from code reality
  - Updates: PRD.md, TDD.md in prototype's docs/
  - Suggests running `/exec` if material changes detected
  - Specify prototype name or use current context

- `/exec [prototype-name]` - Generate/update executive summary
  - Use when: leadership needs current state summary
  - Reads: PRD.md, TDD.md (and optionally code)
  - Updates: EXEC_OVERVIEW.md only
  - Synthesizes technical docs into non-technical leadership summary
  - Specify prototype name or use current context

- `/new-proto [name]` - Create new prototype from templates
  - Creates `prototypes/{name}-prototype/` folder
  - Copies templates from `/templates/` to `prototypes/{name}-prototype/docs/`
  - Initializes empty project structure
  - Asks: Research first or define product scope?

---

## Workflow Examples

**Example 1: Starting fresh**
```
User: "Create a new prototype for expense tracking"
→ Create prototypes/expense-tracking-prototype/ folder
→ Copy templates to prototypes/expense-tracking-prototype/docs/
→ Ask user: Research first or define product scope?
```

**Example 2: Working on existing prototype**
```
User: "Add dark mode to poll-game"
→ Context: prototypes/poll-game-prototype/
→ Product agent: Update PRD with dark mode scope
→ Builder agent: Implement + update TDD.md
→ Suggest: "Dark mode is a visible change. Run `/exec` to update executive summary"
User: "/exec"
→ Update EXEC_OVERVIEW.md with new capability
```

**Example 3: User edits docs directly**
```
User: "I've updated the PRD for poll-game. Build the next feature."
→ Read prototypes/poll-game-prototype/docs/PRD.md
→ Identify what changed
→ Builder agent: Implement new feature
→ Update TDD.md to reflect changes
```

**Example 4: Multi-prototype session**
```
User: "Research best practices for poll-game, then switch to expense-tracking and build the dashboard"
→ Context: prototypes/poll-game-prototype
→ Research agent: Find poll patterns
→ Save findings (user may update PRD)
→ Context: prototypes/expense-tracking-prototype
→ Builder agent: Implement dashboard
→ Update docs for expense-tracking
```

**Example 5: Pause and reflect**
```
User: "Design the onboarding flow for poll-game"
→ Design agent: Create screen flows in DESIGN.md
User: "Let me think about this. I'll get back to you."
→ Wait
User: "Okay, I revised the design doc. Now build screen 1 and 2."
→ Read updated DESIGN.md
→ Builder agent: Implement screens
```

**Example 6: Intelligent tech stack selection**
```
User: "Create a chatbot prototype for customer support using RAG"
→ Analyze: AI/ML product with NLP and vector search
→ Recommend: Python + FastAPI + langchain + Streamlit
→ Ask: "This is an AI product. I recommend Python + FastAPI for best ML library support (langchain, openai, etc.). Streamlit for quick UI or Next.js for polished demo. Sound good?"
User: "Yes, let's use Streamlit for speed"
→ Create prototypes/support-chatbot-prototype/
→ Initialize Python project with dependencies
→ Document stack choice in TDD.md with rationale
```

**Example 7: User overrides default stack**
```
User: "Create a task manager using Django and Vue.js"
→ Recognize: User specified stack (overrides Next.js default)
→ Create prototypes/task-manager-prototype/
→ Use Django + Vue.js as requested
→ Document in TDD.md: "Using Django + Vue.js per user preference"
```

**Example 8: Mobile prototype**
```
User: "Build a fitness tracking app for iOS and Android"
→ Analyze: Mobile application, cross-platform
→ Recommend: React Native + Expo
→ Ask: "For cross-platform prototyping, I recommend React Native. If you need iOS-specific features like HealthKit, we could use native SwiftUI. Thoughts?"
User: "React Native is fine for now"
→ Create prototypes/fitness-tracker-prototype/
→ Initialize React Native + Expo project
```

---

## Tech Stack Selection

**CRITICAL:** Choose the tech stack based on the prototype's PURPOSE, not a default template.

### Decision Process

When a user requests a new prototype:

1. **Analyze the product description** to identify the category:
   - AI/ML product? (chatbot, NLP, computer vision, data analysis)
   - Web application? (dashboard, SaaS, productivity tool)
   - Mobile app? (iOS, Android, cross-platform)
   - Data/analytics? (visualization, reporting, BI)
   - API/backend? (microservice, integration, webhook)

2. **Select appropriate stack** from `/ai-context/03_STACK_AND_DESIGN.md`:
   - AI/ML → Python + FastAPI (best ML library support)
   - Web app → Next.js + TypeScript (fast iteration, broad ecosystem)
   - Mobile → React Native (fast prototyping) or native (if OS-specific features)
   - Data/analytics → Python (if processing) or Node.js + viz libraries
   - API/backend → FastAPI or Express (minimal boilerplate)

3. **Ask user if unsure:**
   - "This looks like an AI product. I recommend Python + FastAPI for best ML library support. Sound good, or prefer something else?"
   - Always allow user to override with their preferred stack

4. **Document the choice** in TDD.md with rationale

### Examples

**User: "Create a chatbot for customer support with RAG"**
→ AI/ML product
→ Choose: Python + FastAPI + Streamlit (or Next.js for polished UI)
→ Rationale: Need langchain, openai, vector database libraries

**User: "Build a task management dashboard"**
→ Web application
→ Choose: Next.js + TypeScript + Tailwind
→ Rationale: Standard CRUD app, need fast iteration

**User: "Create a fitness tracking mobile app"**
→ Mobile application
→ Choose: React Native + Expo
→ Rationale: Cross-platform, faster prototyping

**User: "Build an analytics dashboard showing sales trends"**
→ Data/analytics product
→ Choose: Python + FastAPI + Next.js with Recharts
→ Rationale: Data processing in Python, rich visualization in frontend

**User: "Create a webhook handler for payment processing"**
→ API/backend service
→ Choose: FastAPI or Express
→ Rationale: Lightweight, easy testing, good async support

### User Overrides

**Always respect user preferences:**

**User: "Create a task manager using Django and Vue.js"**
→ Use Django + Vue.js (even though default would be Next.js)

**User: "I want to use Go for the backend"**
→ Use Go (even though Python/Node might be recommended)

**User: "We use React Native at my company"**
→ Use React Native for mobile prototypes

### Stack-Agnostic Principles

**Apply regardless of chosen stack:**
- Mock data over real integrations
- In-memory over databases (unless persistence affects learning)
- No auth unless essential (use fake user)
- No premature abstractions

---

## Creating New Prototypes

When user wants to start a new prototype:

1. **Analyze the product description** and identify the category (AI, web, mobile, data, API)
2. **Select appropriate tech stack** using guidance from "Tech Stack Selection" section above
3. **Confirm with user** if the stack is appropriate, or if they want to override
4. **Choose a descriptive name** (e.g., `task-manager-prototype`)
5. **Create folder structure:**
   ```
   prototypes/{name}-prototype/
   ├── docs/
   │   ├── PRD.md (copied from templates/)
   │   ├── TDD.md (copied from templates/)
   │   └── EXEC_OVERVIEW.md (copied from templates/)
   └── README.md (optional)
   ```
6. **Document tech stack choice** in TDD.md with rationale
7. **Ask user:** Start with research, product definition, or jump to building?
8. **Populate docs** as work progresses
9. **Keep code and docs in sync** throughout

---

## End-of-Build Protocol

After every meaningful change, output:
1. **What changed** (1-3 bullets)
2. **How to demo** (concrete steps)
3. **What we learned** / next question
4. **Ask:** Continue to next step, or pause for review?

---

## Key Differences from Single-Prototype Mode

1. **Multiple contexts:** Track which prototype you're working in
2. **Template preservation:** Never modify `/templates/`, only copy from it
3. **Flexible pacing:** User drives workflow, not predefined sequence
4. **Pause points:** Wait for user confirmation before major phases
5. **Doc editing allowed:** User can edit docs directly between phases
6. **Intelligent routing:** Invoke agents based on immediate intent, not workflow position
