---
description: Reconcile technical docs (PRD/TDD) with current prototype state
---

Reconcile technical documentation with current prototype behavior.

## Prototype Context

**IMPORTANT:** Determine which prototype folder to work in.

1. Check if user specified a prototype name
2. If not specified, list available prototype folders and ask which one
3. Set PROTOTYPE_FOLDER to the chosen prototype (e.g., "poll-game-prototype")

## Task:

Read the current prototype code in `{PROTOTYPE_FOLDER}/` and compare to documentation.

Update **technical docs only**:
- `{PROTOTYPE_FOLDER}/docs/PRD.md` (journey, scope, assumptions, success signals)
- `{PROTOTYPE_FOLDER}/docs/TDD.md` (components, data flow, mocks, limitations)

**Do NOT update EXEC_OVERVIEW.md** - use `/exec` command for that.

## Process:
1. Scan prototype folder to understand current implementation
2. Read existing PRD.md and TDD.md
3. Identify gaps/drift (features in code not documented, or vice versa)
4. Update PRD.md and TDD.md to match reality
5. Flag any undocumented features
6. Flag any documented features that don't exist

## Output:
- Brief summary of PRD/TDD edits
- List of mismatches that needed product decisions (if any)
- Confirmation that technical docs now match prototype
- **If material changes:** Suggest user run `/exec` to update executive summary

End with: "Technical docs (PRD/TDD) synced with prototype. Run `/exec` if leadership summary needs updating. Any questions before continuing?"
