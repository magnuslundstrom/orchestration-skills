---
name: coorc-execution
description: Use when user says "coorc", "orchestrate this execution", "execute this". Orchestrates multi-agent execution by dispatching CLI executors and coordinating via a shared workspace. A plan must be provided with the prompt — if none exists, refuse and ask the user to provide one.
---

# Orchestrate Execution

## Overview

This skill dispatches CLI agents to implement tasks from a plan. The orchestrator writes briefs, dispatches executors, reads notes back, and updates status.

**Why roles, not tools?** By defining abstract roles, the system stays flexible. Swap out which CLI fills the executor role without rewriting the workflow. Each role has a clear contract — the orchestrator doesn't care *how* the executor implements, only that it follows the brief and writes notes back.

## Prerequisites

A plan must be provided with the prompt. If triggered without a plan, refuse and ask the user to provide one.

## Role Mapping

| Task Type | Executor | Reference |
|-----------|----------|-----------|
| Logic (backend, API, hooks, stores, utils, state, data) | Codex CLI | [codex.md](codex.md) |
| UI (markup, styling, wiring interfaces) | Claude CLI | [claude.md](claude.md) |

**Key pattern:** Logic tasks run first and expose interfaces (hooks, utilities, types, component structure). UI tasks consume those interfaces to wire up the final components. The UI executor should never need to invent interfaces, only consume what the logic executor exposed.

See [prompt.md](prompt.md) for the shared workspace structure, brief format, and notes format.

## Workflow

### 1. Setup

1. Generate task slug from feature name
2. Create `.agent/collab/{task-slug}/` with `tasks/` and `notes/` subdirectories
3. Write `CONTEXT.md` — see [prompt.md](prompt.md) for format
4. Write `STATUS.md` — break the plan into well-scoped tasks:
   - Natural chunks (well-bounded units of work, not one-function-per-task)
   - Clear boundary: logic tasks vs UI tasks (determines which executor fills the role)
   - Sequential order respecting dependencies — never parallelize dependent tasks
5. Write `.agent/claude-settings.json` — sandbox config for Claude CLI executor (see [claude.md](claude.md))
6. Ensure `.agent/` is in `.gitignore`

### 2. Execute Tasks

For each task, sequentially:

**a) Orchestrator writes task brief** to `tasks/{nn}-{name}.md` — see [prompt.md](prompt.md) for format.

**b) Dispatch executor** using the invocation template from the relevant CLI reference ([codex.md](codex.md) or [claude.md](claude.md)).

**c) On failure/timeout:** Retry once. If it fails again, flag the user.

**d) Orchestrator reads results:** Read `notes/{nn}-{name}.md` and update `STATUS.md` to `done`.

### 3. Completion

- Verify all tasks in `STATUS.md` are `done`
- Run final integration check (build/lint/test)
- Report to user: what was built, any open questions from notes

## Quick Reference

| Action | How |
|--------|-----|
| Dispatch Codex executor | See [codex.md](codex.md) |
| Dispatch Claude executor | See [claude.md](claude.md) |
| Workspace protocol | See [prompt.md](prompt.md) |
| Task status | Orchestrator tracks in `STATUS.md` |
| Task briefs | `tasks/{nn}-{name}.md` |
| Executor notes | `notes/{nn}-{name}.md` |
| Retry policy | Same prompt once, then flag user |
| Dependencies | Always sequential, never parallelize |
