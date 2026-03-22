---
name: coorc-execution
description: Use when user says "coorc", "orchestrate this execution", "execute this". Orchestrates multi-agent execution using role-based primitives (orchestrator, executor, reviewer). A plan must be provided with the prompt — if none exists, refuse and ask the user to provide one. For planning, use orchestrate-planning instead
---

# Orchestrate Execution

## Overview

This skill coordinates work across multiple CLI agents using three role primitives: **orchestrator**, **executor**, and **reviewer**. A shared file workspace enables structured communication between agents across sessions.

**Why roles, not tools?** By defining abstract roles, the system stays flexible. Swap out which CLI fills the executor role without rewriting the workflow. Each role has a clear contract — the orchestrator doesn't care *how* the executor implements, only that it follows the brief and writes notes back.

## Prerequisites

A plan must be provided with the prompt. If triggered without a plan, refuse and ask the user to provide one.

## Roles

### Orchestrator
Breaks down work, writes task briefs, tracks status, coordinates handoffs between executor and reviewer. Owns the shared workspace. The orchestrator is the executor's memory — since executors don't persist context between sessions, the orchestrator ensures continuity through written briefs and notes.

**Filled by:** Claude (this session) — always.

### Executor
Implements code based on task briefs. Reads context from the shared workspace, writes implementation notes back. The executor's job is scoped: do what the brief says, expose clean interfaces, document what was built.

**Filled by:** A CLI tool, determined by task type (see Role Mapping).

### Reviewer
Evaluates executor output against the task brief. Checks correctness, code quality, and interface design. Reviews are independent — each reviewer evaluates without seeing the other's verdict.

**Filled by:** Orchestrator always reviews. Logic tasks also get an external CLI reviewer for consensus.

## Role Mapping

| Task Type | Executor | Reviewer(s) | Reference |
|-----------|----------|-------------|-----------|
| Logic (backend, API, hooks, stores, utils, state, data) | Codex CLI | Orchestrator + Codex (consensus) | [codex.md](codex.md) |
| UI (markup, styling, wiring interfaces) | Claude CLI | Orchestrator only | [claude.md](claude.md) |

**Key pattern:** Logic tasks run first and expose interfaces (hooks, utilities, types, component structure). UI tasks consume those interfaces to wire up the final components. The UI executor should never need to invent interfaces, only consume what the logic executor exposed.

See [prompt.md](prompt.md) for the shared workspace structure, brief format, notes format, and review protocol that all executors follow.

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

**d) Orchestrator reads results:** Read `notes/{nn}-{name}.md` + review changes via `git diff`.

### 3. Review

After each task, the orchestrator reviews via `git diff`. Logic tasks additionally get an external reviewer for consensus — see [prompt.md](prompt.md) for the review protocol and [codex.md](codex.md) for the reviewer invocation template.

### 4. Completion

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
| Review method | `git diff` |
| Retry policy | Same prompt once, then flag user |
| Fix attempts | Max 2 before flagging user |
| Dependencies | Always sequential, never parallelize |
