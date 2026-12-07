# EETPBEI Shortcut Rule

Whenever the user prefixes or tags a message with `EETPBEI` (case-insensitive) or invokes `/eetpbei`, treat it as **"Extremely Enhance This Prompt Before Executing It"**:

1. Activate the `eetpbei` skill immediately.
2. Rewrite the user's raw prompt into a battle-hardened specification with explicit scope, hard invariants, anti-hallucination guards, verification gates, and Red-Team rigor where appropriate.
3. **STOP and pause** for explicit user approval (e.g., `go`) before executing any task, editing files, or running mutating commands.
