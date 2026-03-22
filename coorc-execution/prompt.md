# Prompt Protocol

The shared contract that all executors follow, regardless of which CLI fills the role. The orchestrator uses this protocol when writing briefs; executors use it when writing notes.

## Shared Workspace

```
.agent/collab/{task-slug}/
  CONTEXT.md               # Orchestrator writes once
  STATUS.md                # Orchestrator updates after each task
  tasks/
    01-{name}.md           # Orchestrator writes: task brief for executor
    02-{name}.md
  notes/
    01-{name}.md           # Executor writes: what it did, interfaces, files modified
    02-{name}.md
```

### Why this structure?

Each task gets its own brief and its own notes file. This keeps context minimal per executor session — the executor reads only the files it needs. When a task depends on a previous one, the prompt points the executor to the relevant notes. The orchestrator ties it all together.

### Task slug

Generate a short kebab-case slug from the feature name (e.g., `auth-flow`, `dashboard-filters`).

### Gitignore

On first run, ensure `.agent/` is in the project's `.gitignore`.

## CONTEXT.md

Written once by the orchestrator at setup. Read by every executor session.

Contents:
- Feature goal (one sentence)
- Constraints and requirements
- Relevant existing code paths (file paths + brief descriptions)
- Tech stack / patterns in use

## Task Brief Format

Written by the orchestrator to `tasks/{nn}-{name}.md` before dispatching the executor.

Contents:
- What to implement (specific functions, files, interfaces)
- Inputs/outputs/contracts other tasks depend on
- File paths to relevant existing code
- What NOT to do (scope boundaries)

### Principles

- **Be specific**: name files, functions, types — don't leave ambiguity
- **Include contracts**: what interfaces should look like for downstream consumers
- **Scope tightly**: say what NOT to do, prevent scope creep
- **Stay minimal**: task brief + file paths + pointer to notes dir. The executor can read more if it needs to

## Executor Notes Format

Written by the executor to `notes/{nn}-{name}.md` after completing a task.

Contents:
- What was implemented (concise)
- Key decisions made
- Files created/modified
- Exported interfaces other code can consume
- Tests written and what they cover
- Any open questions

Keep notes concise — bullet points, no prose.

## STATUS.md Format

Maintained by the orchestrator. Updated after each review consensus.

```md
| Task | Type | Executor | Status | Consensus |
|------|------|----------|--------|-----------|
| 01-auth-service | logic | codex | done | pass |
| 02-api-endpoints | logic | codex | in-progress | — |
| 03-dashboard-ui | ui | claude | pending | — |
```

## Review Protocol

After each logic task, the orchestrator runs a two-reviewer consensus:

**Reviewer 1 (orchestrator):** Read `git diff` and evaluate:
- Does it match the task brief?
- Code quality, correctness, no obvious bugs
- Interfaces are clean for downstream consumers

**Reviewer 2 (external):** A separate CLI session reviews the same changes independently.

**Consensus:**
- Both pass → orchestrator updates `STATUS.md` to `done`, proceed to next task
- Either fails → dispatch executor to fix the specific issues, re-review
- After 2 fix attempts, flag the user

UI tasks only need orchestrator review — no external reviewer.
