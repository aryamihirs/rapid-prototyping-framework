# Rapid Prototyping Framework

A PM-led rapid prototyping system designed for fast learning through demoable artifacts. Built for use with [Claude Code](https://claude.com/claude-code) to maintain sync between product vision, technical implementation, and leadership communication.

## What This Is

This framework helps you:
- Build multiple prototypes simultaneously
- Keep documentation in sync with code automatically
- Maintain clear communication across product, technical, and executive audiences
- Learn fast by building demoable increments

**Key Philosophy:** Speed > Completeness > Polish. This is NOT production software.

## Prerequisites

1. **Claude Code** (Anthropic's official CLI)
   - Download from: https://claude.com/claude-code
   - Requires Claude Pro or API access

2. **Git** (for version control)
   - Install from: https://git-scm.com

3. **Development Tools** (installed as needed per prototype)
   - The framework chooses tech stack based on your prototype type
   - Dependencies are installed when you create each prototype
   - See "Tech Stack Selection" section below for details

## Quick Start

### 1. Clone and Setup

```bash
# Clone this repository
git clone <your-repo-url>
cd rapid-proto-demo

# Open in Claude Code
claude-code .
```

### 2. Create Your First Prototype

Start a conversation with Claude Code:

```
You: "Create a new prototype for task management"
```

Claude will:
- Create `prototypes/task-management-prototype/` folder
- Copy documentation templates
- Ask if you want to start with research or building

### 3. Build Iteratively

```
You: "Build a simple task list with add/complete functionality"
```

Claude will:
- Implement the feature
- Update technical documentation (PRD.md, TDD.md)
- Show you how to demo it

### 4. Keep Leadership Updated

```
You: "/exec"
```

Claude will generate an executive summary in non-technical language.

## Repository Structure

```
rapid-proto-demo/
├── .claude/                    # Claude Code configuration
│   ├── agents/                # Specialized agent definitions
│   │   ├── research.md       # Market research, patterns, examples
│   │   ├── product.md        # Product scope, user journeys
│   │   ├── design.md         # UX flows, screens, microcopy
│   │   └── builder.md        # Implementation and coding
│   ├── commands/              # Custom slash commands
│   │   ├── proto.md          # Build + sync technical docs
│   │   ├── sync-docs.md      # Reconcile docs with code
│   │   └── exec.md           # Generate executive summary
│   └── settings.local.json   # Personal settings (gitignored)
│
├── templates/                  # Documentation templates
│   ├── PRD.md                # Product Requirements template
│   ├── TDD.md                # Technical Design template
│   └── EXEC_OVERVIEW.md      # Executive Summary template
│
├── ai-context/                 # Global context for Claude
│   └── 03_STACK_AND_DESIGN.md # Tech stack and design guidelines
│
├── prototypes/                 # All prototypes (gitignored)
│   ├── your-first-prototype/
│   │   ├── docs/
│   │   │   ├── PRD.md       # Product truth for this prototype
│   │   │   ├── TDD.md       # Technical truth
│   │   │   └── EXEC_OVERVIEW.md  # Leadership summary
│   │   └── (code files)
│   └── another-prototype/
│
├── CLAUDE.md                   # Main instructions for Claude
├── SYSTEM_OVERVIEW.md          # Architecture documentation
├── .gitignore                  # Excludes prototypes/
└── README.md                   # This file
```

## How It Works

### Tech Stack Selection

The framework **intelligently chooses the tech stack** based on your prototype type and requirements. Claude analyzes your product description and selects the best-supported, easiest-to-use tools for that context.

#### Selection Criteria

**AI/ML Products** (NLP, LLMs, data analysis)
- **Backend:** FastAPI (Python) - best ML/AI library support
- **Frontend:** Next.js or Streamlit - depending on complexity
- **Why:** Python ecosystem dominates AI/ML tooling

**Web Applications** (dashboards, SaaS, productivity tools)
- **Full-stack:** Next.js + TypeScript
- **Styling:** Tailwind CSS
- **Why:** Fast iteration, excellent docs, broad ecosystem

**Mobile Applications** (iOS, Android)
- **Cross-platform:** React Native or Flutter
- **Native:** SwiftUI (iOS) / Kotlin (Android) if platform-specific
- **Why:** Faster prototyping with cross-platform, unless native features required

**Data/Analytics Products** (visualization, reporting)
- **Backend:** Python (FastAPI) or Node.js
- **Frontend:** Next.js with D3.js/Recharts
- **Why:** Rich visualization libraries

**API/Backend Services** (microservices, integrations)
- **Fast iteration:** FastAPI (Python) or Express (Node.js)
- **Type safety needed:** NestJS (Node.js)
- **Why:** Minimal boilerplate, easy testing

#### How It Works

1. You describe your prototype: "Create an AI chatbot for customer support"
2. Claude identifies it as an AI product
3. Chooses: FastAPI backend + Next.js frontend
4. Installs dependencies and starts building

#### Overriding Defaults

You can always specify your preferred stack:

```
You: "Create a task manager prototype using Django and Vue.js"
Claude: [Uses Django + Vue.js as requested]
```

#### Tech Stack Configuration

Default recommendations are in `ai-context/03_STACK_AND_DESIGN.md`. Edit this file to:
- Change default choices
- Add new prototype categories
- Specify organizational standards

### Documentation Layers

The system maintains **two documentation layers** per prototype:

1. **Technical Docs** (Auto-updated)
   - `PRD.md` - Product scope, user journey, assumptions
   - `TDD.md` - Architecture, components, data flow
   - Updated automatically when building with `/proto`

2. **Executive Summary** (Manual update)
   - `EXEC_OVERVIEW.md` - Non-technical leadership view
   - Updated only when you run `/exec`
   - Synthesizes PRD + TDD into business language

### Slash Commands

These operate on the current prototype context:

| Command | Purpose | Updates |
|---------|---------|---------|
| `/proto [name]` | Build incrementally + sync technical docs | PRD.md, TDD.md |
| `/sync-docs [name]` | Reconcile docs with current code state | PRD.md, TDD.md |
| `/exec [name]` | Generate/update executive summary | EXEC_OVERVIEW.md |

**Usage:**
```
You: "/proto Add user authentication"
Claude: [implements feature + updates PRD/TDD]

You: "/exec"
Claude: [updates executive summary]
```

### Agents (Automatic Routing)

Claude automatically routes your requests to specialized agents based on intent:

| Agent | Triggered By | Outputs |
|-------|--------------|---------|
| **Research** | "Research poll game tools", "Find dashboard patterns" | Research findings, examples, competitive analysis |
| **Product** | "Define the user journey", "What should be in scope?" | Updated PRD, product decisions |
| **Design** | "Design the onboarding flow", "Create 3 screens for..." | Screen flows, UX patterns, microcopy |
| **Builder** | "Build a login screen", "Add dark mode" | Code + updated technical docs |

You don't call agents directly - just describe what you want and Claude routes it.

## Customization

### Editing Agents

Agents are defined in `.claude/agents/*.md`. Each agent is a markdown file with:

```markdown
---
description: Brief description shown in listings
---

## Role
What this agent does

## Rules
- Specific constraints
- Output requirements

## Process
Step-by-step workflow
```

**To customize an agent:**

1. Open the agent file (e.g., `.claude/agents/builder.md`)
2. Modify the instructions, rules, or process
3. Save the file
4. Changes take effect immediately in new conversations

**Example customization:**
```markdown
# In .claude/agents/builder.md

## Rules
- Use Vue.js instead of React  # Changed from default
- Always add JSDoc comments     # Added new rule
- Run tests after each build    # Added new rule
```

### Creating Custom Commands

Commands are in `.claude/commands/*.md`:

```markdown
---
description: What this command does (shown in /help)
---

Task: $ARGUMENTS

## Instructions for Claude
What Claude should do when this command runs
```

**To create a new command:**

1. Create `.claude/commands/your-command.md`
2. Add description and instructions
3. Use it with `/your-command`

**Example - Create a testing command:**

```markdown
# .claude/commands/test.md
---
description: Run tests for current prototype
---

Run all tests for the current prototype and fix any failures.

## Process:
1. Identify the prototype folder
2. Run the test command (npm test, pytest, etc.)
3. If tests fail, analyze failures
4. Fix failing tests
5. Re-run until all pass
6. Update TDD.md with test results
```

### Modifying Global Context

Edit files in `ai-context/` to change global behavior:

**`ai-context/03_STACK_AND_DESIGN.md`** - Tech stack recommendations by product type

This file contains intelligent defaults for different prototype categories. Edit to:
- Change recommended stacks for each category (AI, web, mobile, etc.)
- Add new product categories
- Specify organizational standards

Example customization:
```markdown
### Web Applications
**Stack:**
- **Full-stack:** SvelteKit + TypeScript  # Changed from Next.js
- **Styling:** TailwindCSS
```

### Changing Templates

Templates in `templates/` are copied to new prototypes. Edit them to change the structure of new prototype docs:

```bash
# Edit templates
vim templates/PRD.md      # Modify product doc structure
vim templates/TDD.md      # Modify technical doc structure
vim templates/EXEC_OVERVIEW.md  # Modify executive summary structure
```

**Note:** Changing templates only affects NEW prototypes. Existing prototypes keep their original structure.

## Common Workflows

### Workflow 1: Research → Design → Build

```
You: "Research task management best practices"
Claude: [Research agent] Finds patterns, examples

You: "Design a simple task management flow"
Claude: [Design agent] Creates screen flows

You: "Build the task list screen"
Claude: [Builder agent] Implements + updates docs

You: "/exec"
Claude: Updates executive summary
```

### Workflow 2: Quick Prototype

```
You: "Create a prototype for expense tracking and build a basic dashboard"
Claude:
- Creates prototypes/expense-tracking-prototype/
- [Product agent] Defines minimal scope
- [Builder agent] Builds dashboard
- Updates PRD.md, TDD.md

You: "/exec"
Claude: Generates executive summary
```

### Workflow 3: Working on Multiple Prototypes

```
You: "Add dark mode to poll-game prototype"
Claude: [Works in prototypes/poll-game-prototype/]

You: "Now build the profile screen for calorie-tracker"
Claude: [Switches to prototypes/calorie-tracker-prototype/]
```

### Workflow 4: Syncing Drifted Docs

```
You: "I manually edited some code. Can you sync the docs?"
Claude: "/sync-docs"
- Reads current code
- Compares to PRD/TDD
- Updates docs to match reality
```

### Workflow 5: AI/ML Prototype (Python Stack)

```
You: "Create a chatbot prototype for customer support using RAG"
Claude:
- Analyzes: AI product, needs ML libraries
- Recommends: Python + FastAPI + langchain + Streamlit
- Asks: "This needs AI libraries. I recommend Python + FastAPI. Streamlit for quick UI or Next.js for polished demo?"

You: "Streamlit is fine"
Claude:
- Creates prototypes/support-chatbot-prototype/
- Initializes: Python, FastAPI, langchain, openai, streamlit
- Documents stack choice in TDD.md
- [Builder agent] Implements basic chatbot
```

### Workflow 6: Mobile App Prototype

```
You: "Build a fitness tracking app for iOS and Android"
Claude:
- Analyzes: Mobile app, cross-platform
- Recommends: React Native + Expo
- Asks: "For prototyping both platforms, React Native + Expo is fastest. Need native iOS features like HealthKit?"

You: "No, React Native is good"
Claude:
- Creates prototypes/fitness-tracker-prototype/
- Initializes: React Native + Expo + TypeScript
- [Builder agent] Builds workout tracking screen
```

### Workflow 7: Data Analytics Prototype

```
You: "Create a sales analytics dashboard with charts"
Claude:
- Analyzes: Data/analytics product
- Recommends: Python for data processing + Next.js with Recharts
- Creates prototypes/sales-analytics-prototype/
- [Builder agent] Builds dashboard with visualizations
- Uses mock CSV data for prototyping
```

### Workflow 8: User Overrides Tech Stack

```
You: "Create a blog platform using Django and Vue.js"
Claude:
- Recognizes: User specified stack
- Creates prototypes/blog-platform-prototype/
- Uses Django + Vue.js (respects user choice)
- Documents: "Using Django + Vue.js per user preference"
```

## Best Practices

### 1. Keep Prototypes Small
- Focus on one primary user journey
- 1-3 files per change
- 5 screens max per iteration

### 2. Pause for Review
Claude will ask after each significant change:
```
"Continue to next step, or pause for review?"
```

Take time to review and adjust direction.

### 3. Update Executive Summary Selectively
Don't run `/exec` after every change. Use it when:
- You've completed a major feature
- Leadership needs an update
- Product direction has shifted

### 4. Mock Liberally
- Use fake data instead of databases
- Mock external APIs
- Add "real" infrastructure only if it changes learning

### 5. Document What Exists
Docs should describe current reality, not aspirational future state.

## Configuration Files

### `.claude/settings.local.json`

Personal preferences (gitignored):

```json
{
  "preferredEditor": "vim",
  "defaultPrototypeStack": "nextjs"
}
```

### `CLAUDE.md`

Main instruction file. Edit this to change:
- Workflow philosophy
- Documentation strategy
- Agent routing rules
- Command behavior

**Example customization:**
```markdown
# In CLAUDE.md

## Operating Principles

- Speed > completeness > polish
- Always write tests first  # Added new principle
- Use TDD approach         # Added new principle
```

## Troubleshooting

### "Which prototype should I work in?"

Claude asks this when context is ambiguous. Either:
- Specify: "Work in poll-game prototype"
- Or choose from the list Claude provides

### Documentation is out of sync

Run `/sync-docs` to reconcile:
```
You: "/sync-docs poll-game"
```

### Want to change default tech stack recommendations

Edit `ai-context/03_STACK_AND_DESIGN.md` to change recommendations for each product type:

**Option 1: Change recommendations for a category**
```markdown
### Web Applications
**Stack:**
- **Full-stack:** SvelteKit  # Changed from Next.js
```

**Option 2: Override for a specific prototype**
```
You: "Use Django for this web app instead"
Claude: [Uses Django as requested]
```

**Option 3: Set organizational standards**
```markdown
### Web Applications
**Stack:**
- **Full-stack:** Your company's standard stack
- **Why:** Organizational requirement
```

### Agent not behaving as expected

1. Check the agent file in `.claude/agents/`
2. Edit the instructions
3. Be specific about rules and constraints

### Command not working

1. Check `.claude/commands/your-command.md` exists
2. Verify the description is set
3. Restart Claude Code conversation

## Advanced Usage

### Multi-Agent Parallel Execution

You can request multiple agents work in parallel:

```
You: "Research dashboard patterns while building the login screen for my app"
Claude:
- [Research agent] Runs in parallel
- [Builder agent] Runs in parallel
- Both complete simultaneously
```

### Custom Prototype Templates

Create template variants for different prototype types:

```bash
mkdir templates/mobile-app/
cp templates/*.md templates/mobile-app/
# Edit templates/mobile-app/*.md for mobile-specific structure
```

Then reference in commands:
```
You: "Create a mobile prototype for fitness tracking"
Claude: [Uses mobile templates if configured]
```

### Integrating with CI/CD

Since prototypes are gitignored, you can:
- Keep framework in one repo
- Deploy prototypes separately
- Share framework across teams
- Version control only the process

## Support and Resources

- **Claude Code Docs**: https://code.claude.com/docs
- **Issues**: Report bugs or request features via GitHub Issues
- **Framework Updates**: Pull latest changes: `git pull origin main`

## Philosophy

This framework is designed for **learning velocity**, not production readiness:

- Prototypes are temporary and disposable
- Documentation serves communication, not compliance
- Architecture emerges from experimentation
- Speed of learning > code quality

**When to graduate from prototyping:**
- You've validated core assumptions
- User journey is clear and tested
- Technical approach is proven
- Ready to invest in production quality

At that point, start a new production repo using learnings from your prototypes.

## License

[Your License Here]

## Contributing

Contributions welcome! To contribute:

1. Fork the repository
2. Create a feature branch
3. Test your changes with Claude Code
4. Submit a pull request

Focus contributions on:
- New agent templates
- Improved commands
- Better documentation templates
- Workflow optimizations
