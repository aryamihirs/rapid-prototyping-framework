---
description: Generate/update executive summary (EXEC_OVERVIEW.md) from technical docs
---

Generate or update the executive summary based on current technical documentation.

## Prototype Context

**IMPORTANT:** Determine which prototype folder to work in.

1. Check if user specified a prototype name
2. If not specified, list available prototype folders and ask which one
3. Set PROTOTYPE_FOLDER to the chosen prototype (e.g., "poll-game-prototype")

## Task:

Update `{PROTOTYPE_FOLDER}/docs/EXEC_OVERVIEW.md` by synthesizing information from technical docs.

This is the **single source of truth** for generating the executive summary.

## Before Updating:
- Read `{PROTOTYPE_FOLDER}/docs/PRD.md` for product context
  - Extract: problem, target user, scope, assumptions, success signals
- Read `{PROTOTYPE_FOLDER}/docs/TDD.md` for technical state
  - Extract: what's built, architecture, known limitations
- Optionally scan prototype code to verify current state

## Generate EXEC_OVERVIEW with:
- **What this is** (1-2 sentences, non-technical)
- **Who it's for** (primary persona)
- **Problem** (why this matters to leadership)
- **What works today** (current capabilities, highlight wins)
- **What's missing (by design)** (intentional exclusions, not failures)
- **Key Risks / Unknowns** (what could block us, what we don't know)
- **Next Learning Milestone** (what we aim to learn/validate next)

## Constraints:
- Non-technical language (avoid jargon, explain concepts)
- Outcome-focused (impact, not implementation details)
- Honest about state (no overpromising)
- If nothing material changed since last version, note: "No material change" + why

## Output:
- Brief summary of updates made to EXEC_OVERVIEW.md
- Highlight what changed since last version (if applicable)
- Confirm it's ready for leadership review

End with: "Executive summary updated. Ready for leadership review. Continue working or pause?"
