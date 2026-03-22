# Orchestration Skills

A skill collection for Claude Code that orchestrates multi-agent collaboration using role-based primitives.

## Philosophy

Define roles, not tools. The system uses three primitives — **orchestrator**, **executor**, **reviewer** — and maps them to the best available tool for each task type. Swap out a tool without rewriting the workflow.

## Roles

| Role | Responsibility |
|------|---------------|
| Orchestrator | Breaks down work, writes briefs, tracks status, coordinates handoffs |
| Executor | Implements code based on briefs, writes notes back |
| Reviewer | Evaluates output against the brief |

## Default Role Mapping

| Task Type | Executor | Reviewer(s) |
|-----------|----------|-------------|
| Logic (backend, hooks, stores, utils, state, data) | Codex CLI (`codex exec --full-auto`) | Claude + Codex (consensus) |
| UI (markup, styling, wiring interfaces) | Claude subagent | Orchestrator only |

The orchestrator is always Claude (this session).

## Key Concepts

- **Roles over tools**: Workflow references orchestrator/executor/reviewer — tool-specific commands live only in invocation templates
- **Interface-first**: Logic executor exposes interfaces first, UI executor consumes them — never the reverse
- **Review consensus**: After each logic task, both the orchestrator and an external reviewer evaluate. Both must pass. Max 2 fix attempts before flagging the user
- **TDD by default**: Logic executor uses test-driven development. Tests verify behavior through public interfaces
- **Shared workspace**: `.agent/collab/{feature-slug}/` provides structured communication. Orchestrator writes briefs, executor writes notes back
- **Orchestrator as memory**: Executors may not persist context between sessions. The orchestrator ensures continuity through written briefs and notes
- **Autonomous execution**: Once triggered, the orchestrator executes all tasks without asking for approval between steps

## Skills

| Skill | Trigger | Purpose |
|-------|---------|---------|
| `orchestrate-execution` | "coorc", "orchestrate this", "execute this" | Execute an existing plan using role-based multi-agent orchestration |
| `orchestrate-planning` | *(coming soon)* | Collaborative planning before execution |

## Setup

Skills are symlinked into `~/.claude/skills/` so Claude Code auto-discovers them. The source of truth lives in this repo.

```
~/.claude/skills/orchestrate-execution -> /path/to/orchestration-skills/orchestrate-execution
```
