---
name: eetpbei
description: >-
  Shortcut for "Extremely Enhance This Prompt Before Executing It" (triggered by
  /eetpbei or the keyword EETPBEI). Rewrites the user's raw prompt into a
  battle-hardened, flagship-grade specification with explicit constraints,
  verification gates, and failure-mode guards, then pauses for user approval
  ("go") before executing.
---

# EETPBEI: Extremely Enhance This Prompt Before Executing It

Triggered whenever the user invokes `/eetpbei` or writes `EETPBEI` (case-insensitive) alongside a prompt or request.

## Strict Two-Phase Protocol

### Phase 1: Enhance & Hold (DO NOT EXECUTE YET)

Do **not** execute the underlying task, edit project files, or run mutating commands yet. Your only job in Phase 1 is to transform the user's raw prompt into a production-grade, red-team-hardened prompt and wait for approval.

1. **Diagnose the Raw Prompt**
   - Identify the true underlying objective, hidden assumptions, ambiguous scope, missing verification gates, and likely failure modes or AI laziness shortcuts.
2. **Engineer the Enhanced Prompt**
   Upgrade the prompt using high-leverage prompt engineering:
   - **Role & Mandate:** Assign a precise specialist role and clear scope boundaries (what is in scope and what is strictly out of scope).
   - **Context & Ground Truth:** Anchor on exact files, repos, HEADs, data sources, or constraints rather than vague references.
   - **Hard Invariants & Anti-Hallucination Rules:** Add non-negotiable rules (e.g., exact `file:line` citations, `[UNVERIFIED]` tags for anything not directly observed, read-only guards when auditing, brand/style invariants when creating copy or assets).
   - **Execution Workflow & Adversarial Rigor:** Structure the work into clear phases. For strategic, creative, or high-stakes deliverables, bake in a ruthless Red-Team / self-critique pass before finalizing.
   - **Explicit Output Schema & Done Criteria:** Define exact deliverables, formatting, and programmatic self-verification checks.
3. **Present & Pause**
   - Output the full **Enhanced Prompt** cleanly so the user can review it at a glance.
   - Include a brief **What Changed** summary (3-5 crisp bullets explaining the biggest upgrades and loopholes closed).
   - End by asking for approval (e.g., *"Reply `go` to execute, or tell me any tweaks you want first."*).
   - **STOP.** Do not start executing until the user explicitly approves.

### Phase 2: Execute on Approval

Once the user replies `"go"` (or approves with adjustments):
- Execute the approved enhanced prompt diligently from start to finish.
- Enforce every invariant, verification check, and output requirement defined in the enhanced prompt.
