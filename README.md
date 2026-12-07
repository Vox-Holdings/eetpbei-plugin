# EETPBEI: Extremely Enhance This Prompt Before Executing It

![License: MIT](https://img.shields.io/badge/License-MIT-10B981.svg)
![Antigravity Plugin](https://img.shields.io/badge/Antigravity-Plugin-22D3EE.svg)
![Version](https://img.shields.io/badge/Version-1.0.0-0B1222.svg)

An open-source [Google Antigravity](https://antigravity.google) plugin that adds the `/eetpbei` slash command and `EETPBEI` shortcut to every conversation.

Built by **Brandon / Vox Holdings** (creators of [Liaison Reply](https://LiaisonReply.com)).

## Why EETPBEI?

Most AI mistakes happen before the agent runs its first tool: a vague one-liner leads to silent assumptions, missed edge cases, and wasted rework.

`/eetpbei` enforces a strict **Two-Phase Protocol**:

1. **Phase 1 (Enhance & Hold):** Before editing any files or running mutating commands, the agent diagnoses your raw prompt and rewrites it into a battle-hardened specification with:
   - Specialist role and strict scope boundaries
   - Ground-truth anchors (exact files, repos, constraints)
   - Hard invariants and anti-hallucination rules (`file:line` citations, `[UNVERIFIED]` tags)
   - Adversarial / Red-Team quality gates
   - Explicit deliverables and programmatic verification checks
   Then it **stops and waits** for your approval.
2. **Phase 2 (Execute on `go`):** Once you review the spec and reply `go` (or tweak a detail), the agent executes it end-to-end against every gate.

## Before vs. After Example

**Raw Prompt:**
```text
/eetpbei audit our checkout flow and fix any bugs
```

**What `/eetpbei` Produces Before Touching a Single File:**
- Locks scope strictly to checkout files and blocks unrelated refactors
- Defines exact failure modes to check (race conditions, webhook idempotency, entitlement sync, error recovery)
- Requires `file:line` evidence for every finding and a Red-Team pass on proposed fixes
- Adds mandatory verification gates (typecheck, unit tests, edge-case checks)
- Pauses and asks: *"Reply `go` to execute, or tell me any tweaks you want first."*

## Usage

In any Antigravity chat:

```text
/eetpbei Audit our checkout flow for edge cases and fix any race conditions
```

Or without the slash:

```text
EETPBEI write a launch-ready landing page hero for my app
```

Review the enhanced specification, then reply `go` to execute.

## Quick Install

### Option 1: One-Command Global Install (All Projects)

**Windows (PowerShell):**
```powershell
git clone https://github.com/Vox-Holdings/eetpbei-plugin.git "$env:USERPROFILE\.gemini\config\plugins\eetpbei"
```

**macOS / Linux:**
```bash
git clone https://github.com/Vox-Holdings/eetpbei-plugin.git ~/.gemini/config/plugins/eetpbei
```

### Option 2: Download ZIP (No Git Required)
1. Download `eetpbei-plugin-v1.0.0.zip` from the [Releases](https://github.com/Vox-Holdings/eetpbei-plugin/releases) page.
2. Extract it into:
   - **Windows:** `%USERPROFILE%\.gemini\config\plugins\eetpbei\`
   - **macOS / Linux:** `~/.gemini/config/plugins/eetpbei/`

### Option 3: Share With Your Team in a Single Repo
Copy `skills/eetpbei/SKILL.md` into `.agents/skills/eetpbei/SKILL.md` inside your project repository and commit it.

## License

MIT License. Copyright (c) 2026 Brandon / Vox Holdings. See [LICENSE](./LICENSE).
