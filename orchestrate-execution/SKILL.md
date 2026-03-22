---
name: orchestrate-execution
description: Use when user says "orchestrate this", "execute this", "use codex", "codex mode", or similar phrases indicating they want Claude to orchestrate Codex for code implementation. Requires a plan to already exist. For planning, use orchestrate-planning instead
---

# Orchestrate Execution

## Overview

Claude orchestrates Codex CLI (`codex exec`) as the code-writing engine while handling review, UI work, and task coordination. A shared file workspace (`.agent/collab/{task-name}/`) enables structured communication between agents. A plan must already exist before triggering this skill.

## Architecture

```
Plan exists → Skill triggered
  → Claude breaks plan into scoped tasks (in .agent/collab/)
  → For each logic task:
      Claude writes context/task files
      → Codex implements (logic, backend, frontend state)
      → Claude reviews + Codex review session → consensus
      → Fix if needed → next task
  → Claude subagent wires UI using Codex's exposed interfaces
  → Final integration check
```

**Separation of concerns:**
- **Codex**: All logic — backend, API calls, hooks, stores, utils, state management, data layer
- **Claude subagent**: UI only — component markup, styling, wiring up interfaces Codex exposed
- **Claude (orchestrator)**: Task breakdown, file coordination, review consensus, flow control

## Shared Workspace

### Structure

```
.agent/collab/{task-slug}/
  CONTEXT.md       # Claude writes: feature overview, goals, constraints, relevant code
  PLAN.md          # Claude writes: full task breakdown with status tracking
  tasks/
    01-{name}.md   # Claude writes: specific task brief for Codex
  CODEX_NOTES.md   # Codex appends: what it did, decisions, files modified, questions
```

### Gitignore

On first run, ensure `.agent/collab/` is in the project's `.gitignore`.

### Task slug

Generate a short kebab-case slug from the feature name (e.g., `auth-flow`, `dashboard-filters`).

## Workflow

### 1. Setup

When triggered:

1. Generate task slug from feature name
2. Create `.agent/collab/{task-slug}/` directory
3. Write `CONTEXT.md` — read relevant files first, include:
   - Feature goal (one sentence)
   - Constraints and requirements
   - Relevant existing code paths (file paths + brief descriptions)
   - Tech stack / patterns in use
4. Write `PLAN.md` — break the existing plan into well-scoped tasks:
   - Natural chunks (not one-function-per-task, but well-bounded units of work)
   - Clear boundary: logic tasks (Codex) vs UI tasks (Claude subagent)
   - Each task gets a status: `pending` | `in-progress` | `done` | `failed`
5. Ensure `.agent/collab/` is in `.gitignore`

### 2. Execute Logic Tasks (Codex)

For each logic task:

**a) Write task brief** to `tasks/{nn}-{name}.md`:
- What to implement (be specific — functions, files, interfaces)
- Inputs/outputs/contracts other tasks depend on
- Relevant context (reference CONTEXT.md but include key details inline)
- What NOT to do (scope boundaries)

**b) Invoke Codex:**
```bash
codex exec --full-auto "$(cat <<'EOF'
Read .agent/collab/{task-slug}/CONTEXT.md for project context.
Read .agent/collab/{task-slug}/tasks/{nn}-{name}.md for your specific task.

Use TDD (test-driven-development skill) for implementation:
- Write test first, watch it fail, write minimal code to pass
- Vertical slices: one test → one implementation → repeat
- Tests verify behavior through public interfaces, not implementation details

Implement the task. After you're done, append to .agent/collab/{task-slug}/CODEX_NOTES.md:
- What you implemented (concise)
- Key decisions made
- Files created/modified
- Exported interfaces other code can consume
- Tests written and what they cover
- Any open questions

Keep notes concise — bullet points, no prose.
EOF
)"
```

**c) On failure/timeout:** Retry once. If it fails again, flag the user immediately.

**d) Read results:** Read `CODEX_NOTES.md` + review the actual diff.

### 3. Review Loop

After each Codex task, run a two-reviewer consensus:

**Reviewer 1 — Claude:** Read the diff and evaluate:
- Does it match the task brief?
- Code quality, correctness, no obvious bugs
- Interfaces are clean for downstream consumers

**Reviewer 2 — Codex review session:**
```bash
codex exec --full-auto "$(cat <<'EOF'
Review the recent changes in this repository. Context: .agent/collab/{task-slug}/CONTEXT.md
Task that was implemented: .agent/collab/{task-slug}/tasks/{nn}-{name}.md

Evaluate:
- Correctness and edge cases
- Code quality and maintainability
- Whether interfaces are well-designed for consumers

Write a concise review to .agent/collab/{task-slug}/REVIEW.md
Use format: PASS/FAIL with bullet points for issues.
EOF
)"
```

**Consensus:**
- Both pass → update task status to `done`, proceed
- Either fails → dispatch Codex to fix the specific issues, re-review
- After 2 fix attempts, flag the user

### 4. Execute UI Tasks (Claude Subagent)

Once logic tasks expose their interfaces:

- Dispatch a Claude subagent to wire up the UI
- Subagent reads `CODEX_NOTES.md` to understand available interfaces
- Subagent builds component markup, styling, and integration
- No separate Codex review needed for UI — Claude is trusted here

### 5. Completion

- Update all task statuses in `PLAN.md`
- Do a final integration check (build/lint/test)
- Report to user: what was built, any open questions from CODEX_NOTES.md

## Prompt Principles

When writing task briefs for Codex:
- **Be specific**: name files, functions, types — don't leave ambiguity
- **Include contracts**: what interfaces should look like for downstream consumers
- **Scope tightly**: say what NOT to do, prevent scope creep
- **Keep concise**: Codex loses nothing between sessions, so front-load context but don't over-explain

## Quick Reference

| Action | How |
|--------|-----|
| Invoke Codex | `codex exec --full-auto "{prompt}"` |
| Workspace | `.agent/collab/{task-slug}/` |
| Task status | Track in `PLAN.md` |
| Codex writes to | `CODEX_NOTES.md` (append) |
| Review output | `REVIEW.md` (overwrite per review) |
| Retry policy | Once on failure, then flag user |
| UI work | Claude subagent, no Codex review |
| Fix attempts | Max 2 before flagging user |
