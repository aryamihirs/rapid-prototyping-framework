---
description: Build prototype incrementally + sync technical docs (PRD/TDD)
---

Task: $ARGUMENTS

## Prototype Context

**IMPORTANT:** Determine which prototype folder to work in.

1. Check if user specified a prototype name in the task
2. If not specified, list available prototype folders and ask which one
3. Set PROTOTYPE_FOLDER to the chosen prototype (e.g., "poll-game-prototype")

All file paths below are relative to PROTOTYPE_FOLDER.

## Rules:
- Implement the smallest demoable increment (1–3 files max)
- Work within the PROTOTYPE_FOLDER directory
- After implementing, update **technical docs only**:
  - `{PROTOTYPE_FOLDER}/docs/PRD.md` (product scope, assumptions, journey)
  - `{PROTOTYPE_FOLDER}/docs/TDD.md` (architecture, components, data flow)
- Docs must be honest: describe what exists now, not aspirational future state

## Before Building:
- Read existing docs in `{PROTOTYPE_FOLDER}/docs/` for context
- Understand current architecture from TDD.md
- Check PRD.md for scope and assumptions

## After Building:
- Update PRD.md and TDD.md in `{PROTOTYPE_FOLDER}/docs/`
- Ensure code and technical docs stay in sync
- **If change is material to leadership:** Suggest user run `/exec` to update executive summary

## End with:
1) What changed (1–3 bullets)
2) How to demo/verify (steps)
3) What we learned / next question
4) If material change: "This change may require updating the executive summary. Run `/exec` to refresh EXEC_OVERVIEW.md"
5) Ask: Continue to next step, or pause for review?
