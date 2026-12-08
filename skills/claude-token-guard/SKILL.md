---
name: claude-token-guard
description: Enforce minimal-diff coding, single-file test verification, and context-window hygiene in Claude Code, Cursor, Codex, or WorkBuddy to cut token waste by 50%+.
---

# Claude Token Guard & Minimal-Diff Skill

Activate this skill during feature implementation, bug fixes, and code reviews to prevent runaway context consumption and unintended regressions.

## Execution Protocol

1. **Targeted Search First**:
   - Use exact symbol search (`rg -n "functionName" src/`) instead of reading entire directories or generated artifacts (`dist/`, `.next/`, `build/`, lockfiles).
   - Read only the relevant line range of large files (>400 lines).
2. **5-Bullet Pre-Edit Plan**:
   - For changes spanning more than 2 files, state the exact files, root cause, and verification command before applying edits.
3. **Minimal-Diff Edits**:
   - Touch only the lines required to solve the user's request.
   - Never bundle opportunistic formatting, dependency upgrades, or speculative abstractions into a bug fix.
4. **Single-File Verification**:
   - Run the narrowest test file first (e.g. `npx vitest run path/to/spec.ts` or `pytest path/to/test_x.py -q`) plus static typecheck before running the full suite.
5. **Context Hygiene Reminder**:
   - When a self-contained task is verified and committed, summarize the outcome in 3 lines and recommend `/clear` before switching to an unrelated feature.
