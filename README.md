# Orchestration Skills

A skill collection for Claude Code that orchestrates multi-agent collaboration between Claude and OpenAI Codex CLI.

## Philosophy

Use the right model for the right job. Claude orchestrates, plans, and handles UI. Codex writes logic and backend code. Both review each other's work.

## Agent Roles

| Role | Agent | Model |
|------|-------|-------|
| Orchestrator | Claude | Opus |
| Planning | Claude | Opus |
| Logic / Backend | Codex | GPT |
| Frontend state / hooks / utils | Codex | GPT |
| UI markup / styling | Claude subagent | Opus |
| Code review | Both (consensus) | GPT + Opus |

## Key Concepts

- **Logic model = GPT**: All non-UI code goes through Codex (`codex exec --full-auto`). Backend, API calls, stores, hooks, utilities, state management.
- **UI model = Claude**: Component markup, styling, and wiring up interfaces that Codex exposed. Claude is trusted here — no Codex review needed.
- **Review consensus**: After each logic task, both Claude and a separate Codex review session evaluate the code. Both must pass. Max 2 fix attempts before flagging the user.
- **TDD by default**: Codex is instructed to use test-driven development for all logic tasks. Tests verify behavior through public interfaces, not implementation details.
- **Shared workspace**: `.agent/collab/{feature-slug}/` in the project root provides structured communication between agents. Claude writes context and task briefs, Codex writes notes back.
- **No context loss**: Claude holds all context across tasks. Each Codex session gets a self-contained brief — Codex doesn't need memory between calls.
- **Autonomous execution**: Once triggered, Claude executes all tasks without asking for approval between steps. The user reviews the final output.

## Skills

| Skill | Trigger | Purpose |
|-------|---------|---------|
| `orchestrate-execution` | "orchestrate this", "use codex", "codex mode" | Execute an existing plan using Codex for logic and Claude for UI |
| `orchestrate-planning` | *(coming soon)* | Collaborative planning before execution |

## Setup

Skills are symlinked into `~/.claude/skills/` so Claude Code auto-discovers them. The source of truth lives in this repo.

```
~/.claude/skills/orchestrate-execution -> /path/to/orchestration-skills/orchestrate-execution
```
