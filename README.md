# EETPBEI: Extremely Enhance This Prompt Before Executing It

An Antigravity plugin that adds the `/eetpbei` slash command and `EETPBEI` shortcut to every conversation.

Created by **Brandon / Vox Holdings** (makers of [Liaison Reply](https://LiaisonReply.com)).

## Why EETPBEI?

Most AI failures happen before the agent runs its first tool: a vague prompt leads to missed edge cases, silent assumptions, and 20 minutes of wasted rework.

`/eetpbei` enforces a strict **Two-Phase Protocol**:

1. **Phase 1 (Enhance & Hold):** Before touching any files or running mutating commands, the agent diagnoses your raw prompt and rewrites it into a battle-hardened specification with:
   - Exact specialist role & scope boundaries
   - Ground-truth anchors (files, repos, constraints)
   - Hard invariants & anti-hallucination rules (`file:line` citations, `[UNVERIFIED]` tags)
   - Adversarial / Red-Team quality gates
   - Explicit output schema & programmatic verification checks
   Then it **pauses** and waits for your approval.
2. **Phase 2 (Execute on `go`):** Once you review the enhanced spec and reply `go` (or request tweaks), the agent executes it end-to-end against every gate.

## Usage

In any Antigravity chat:

```text
/eetpbei Audit our checkout flow for edge cases and fix any race conditions
```

Or without the slash:

```text
EETPBEI write a launch-ready landing page hero for my app
```

Review the enhanced prompt, then reply `go` to execute.

## Installation

### Global (all projects)
Copy this folder into your Antigravity global plugins directory:

- **Windows:** `%USERPROFILE%\.gemini\config\plugins\eetpbei\`
- **macOS / Linux:** `~/.gemini/config/plugins/eetpbei/`

### Single Repository (share with your team)
Copy `skills/eetpbei/SKILL.md` into `.agents/skills/eetpbei/SKILL.md` inside your repository and commit it.

## License

MIT License. Copyright (c) 2026 Brandon / Vox Holdings. See [LICENSE](./LICENSE).
