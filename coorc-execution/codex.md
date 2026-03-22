# Codex CLI Reference

Invocation patterns for when Codex fills the executor or reviewer role. Codex runs via `codex exec --full-auto` which executes non-interactively.

## Invocation Flags

```bash
codex exec --full-auto "prompt here"
```

| Flag | Why |
|------|-----|
| `exec` | Non-interactive headless mode — no TUI, no user interaction |
| `--full-auto` | Sets sandbox to `workspace-write` and approvals to `never`. The executor can read any file, write within the workspace, and execute commands — all within an OS-level sandbox |

### Sandbox (built-in)

`--full-auto` automatically enables sandboxing via Apple Seatbelt (macOS) or Docker (Linux):
- **Reads**: any file on the system
- **Writes**: workspace directory, `$TMPDIR`, `~/.codex` only
- **Network**: disabled
- **Commands**: execute freely, but confined to sandbox boundaries

This is equivalent to `--sandbox workspace-write`. No additional configuration needed.

### Optional Flags

| Flag | When to use |
|------|-------------|
| `--json` | Emit all events as JSONL to stdout (not just the final message) |
| `--color never` | Strip ANSI codes for clean programmatic parsing |
| `-C <dir>` | Set working directory (if orchestrator's cwd differs from project root) |
| `-o <file>` | Write final message to a file |
| `--model <model>` | Override the default model |
| `--skip-git-repo-check` | Allow running outside a git repo (rarely needed) |

### Context Injection

Codex has no `--system-prompt` flag. Instead it reads `AGENTS.md` files at `~/`, repo root, and cwd. For orchestrated execution, the workspace briefs (`.agent/collab/`) serve the same purpose — no `AGENTS.md` changes needed.

## Codex as Executor

```bash
codex exec --full-auto "$(cat <<'EOF'
Read .agent/collab/{task-slug}/CONTEXT.md for project context.
Read .agent/collab/{task-slug}/tasks/{nn}-{name}.md for your specific task.

Previous task notes are available in .agent/collab/{task-slug}/notes/
if you need context on what was already built.

Use TDD for implementation:
- Write test first, watch it fail, write minimal code to pass
- Vertical slices: one test → one implementation → repeat
- Tests verify behavior through public interfaces, not implementation details

Implement the task. When done, write to .agent/collab/{task-slug}/notes/{nn}-{name}.md:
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

## Codex as Reviewer

```bash
codex exec --full-auto "$(cat <<'EOF'
Review the recent changes in this repository.
Context: .agent/collab/{task-slug}/CONTEXT.md
Task brief: .agent/collab/{task-slug}/tasks/{nn}-{name}.md
Implementation notes: .agent/collab/{task-slug}/notes/{nn}-{name}.md

Evaluate:
- Correctness and edge cases
- Code quality and maintainability
- Whether interfaces are well-designed for consumers

Write a concise review (PASS/FAIL with bullet points) to stdout.
EOF
)"
```

## Failure Handling

- On failure or timeout: retry the same prompt once
- If it fails again: flag the user
- On review failure: dispatch Codex to fix the specific issues cited in review
- Max 2 fix attempts before flagging the user
