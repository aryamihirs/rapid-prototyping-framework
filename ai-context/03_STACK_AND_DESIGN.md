# Stack + Design Guardrails (Rapid Prototyping)

## Multi-Prototype Organization

This workspace supports multiple prototypes. Each prototype:
- Lives in its own folder in `/prototypes/` (e.g., `prototypes/poll-game-prototype/`)
- Has its own `docs/` subfolder with PRD, TDD, EXEC_OVERVIEW
- Uses templates from `/templates/` when created
- Is self-contained (dependencies, code, docs all in one folder)
- All prototypes are gitignored to keep the repo clean

**When working:**
- Confirm which prototype folder you're working in (should be in `/prototypes/`)
- Update docs in that prototype's `docs/` folder only
- Never modify `/templates/` directly

---

## Tech Stack Selection (Context-Aware)

**IMPORTANT:** Choose the tech stack based on the prototype's PURPOSE and REQUIREMENTS, not a one-size-fits-all approach.

### AI/ML Products (NLP, LLMs, Computer Vision, Data Science)

**When to use:** Prototypes involving AI models, natural language processing, machine learning, data analysis

**Stack:**
- **Backend:** FastAPI (Python) - best ML/AI library ecosystem
  - Libraries: langchain, openai, transformers, scikit-learn, pandas, numpy
  - Why: Python dominates AI/ML tooling and has the best library support
- **Frontend:**
  - Simple UIs: Streamlit (fastest for data/AI apps)
  - Complex UIs: Next.js + TypeScript (for polished demos)
- **Data:**
  - In-memory for prototypes
  - PostgreSQL with pgvector if vector storage needed
  - Redis for caching

**Examples:**
- Chatbot with RAG
- Document analysis tool
- Sentiment analysis dashboard
- Image classification app

---

### Web Applications (SaaS, Dashboards, Productivity Tools)

**When to use:** Standard web apps, CRUD applications, business tools, dashboards

**Stack:**
- **Full-stack:** Next.js + TypeScript
  - Why: Fast iteration, excellent docs, broad ecosystem, easy deployment
- **Styling:** Tailwind CSS + shadcn/ui
- **State:** React hooks, TanStack Query for server state
- **Backend:**
  - Simple: Next.js API routes
  - Complex: Separate Express/NestJS backend
- **Data:** In-memory → SQLite → PostgreSQL (only if persistence needed)

**Examples:**
- Task management app
- Team collaboration tool
- Analytics dashboard
- Admin panel

---

### Mobile Applications (iOS, Android)

**When to use:** Mobile-first experiences, native device features

**Stack:**
- **Cross-platform (default):** React Native + TypeScript
  - Why: Faster prototyping, single codebase, good for most use cases
  - Expo for even faster setup
- **Native (when needed):**
  - iOS: SwiftUI (if iOS-specific features required)
  - Android: Kotlin + Jetpack Compose (if Android-specific features)
- **Backend:** FastAPI or Next.js API routes
- **State:** React hooks, React Query, or Zustand

**When to go native:**
- Platform-specific features (ARKit, HealthKit, etc.)
- Performance-critical apps
- Deep OS integration needed

**Examples:**
- Fitness tracking app
- Location-based service
- Camera/photo app
- Social media client

---

### Data/Analytics Products (Visualization, Reporting, BI)

**When to use:** Data-heavy prototypes with charts, graphs, dashboards

**Stack:**
- **Backend:** Python (FastAPI) or Node.js (Express)
  - Python if data processing/analysis needed
  - Node.js if just serving pre-processed data
- **Frontend:** Next.js + TypeScript
  - Visualization: Recharts, D3.js, or Plotly
- **Data:**
  - Mock CSV/JSON for prototypes
  - DuckDB for local SQL analytics
  - PostgreSQL if multi-user needed

**Examples:**
- Sales analytics dashboard
- Data exploration tool
- Business intelligence report
- Real-time metrics viewer

---

### API/Backend Services (Microservices, Integrations, Webhooks)

**When to use:** Backend-focused prototypes, API design, integrations

**Stack:**
- **Fast iteration:** FastAPI (Python) or Express (Node.js)
  - FastAPI: Better docs, type validation, async by default
  - Express: Lighter, more flexible, huge ecosystem
- **Type safety critical:** NestJS (Node.js + TypeScript)
- **Testing:** pytest (Python) or jest (Node.js)
- **Data:** In-memory → PostgreSQL/MongoDB as needed

**Examples:**
- Payment webhook handler
- Third-party API integration
- Notification service
- Data transformation pipeline

---

### Choosing the Right Stack

**Ask these questions:**

1. **Is AI/ML core to the product?** → Python + FastAPI
2. **Is it mobile-first?** → React Native (or native if OS features needed)
3. **Is it data/analytics heavy?** → Python or Node.js + visualization libs
4. **Is it a standard web app?** → Next.js + TypeScript
5. **Is it backend/API focused?** → FastAPI or Express

**User can always override:**
- If user specifies a stack, use it
- If user has organizational standards, follow them
- If user wants to learn a specific technology, accommodate

**Default fallback:** Next.js + TypeScript (most versatile for web)

---

## Stack-Agnostic Rules

**Apply to ALL prototypes regardless of stack:**

- **Mock liberally:** Prefer mock data over real integrations
- **In-memory first:** Prefer in-memory over databases
- **Add infra only if needed:** Use real databases/APIs only if it changes learning outcome
- **No auth unless essential:** Use fake user/session if needed
- **No premature abstractions:** Keep it simple until patterns emerge

---

## Prototype Rules

- Prefer mock data over integrations
- Prefer in-memory over database
- Add "real" infra ONLY if it changes learning outcome
- No premature abstractions

---

## Design Guidelines (Demo-First)

- 1 primary flow per screen
- Clear hierarchy: title → value → primary CTA
- Max 5 screens per prototype iteration
- Visible loading / empty / error states
- Copy answers: what is this, why it matters, what to do next

---

## Definition of Done (Prototype)

A prototype is "done" when:
- Happy path works end-to-end
- UX is understandable in <30 seconds
- Data is consistent (even if fake)
- PRD, TDD, EXEC_OVERVIEW are updated
