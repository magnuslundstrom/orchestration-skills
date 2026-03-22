# Claude CLI Reference

Invocation patterns for when Claude fills the executor role. Claude runs via `claude -p` which executes non-interactively and prints the response.

## Invocation Flags

```bash
claude -p \
  --dangerously-skip-permissions \
  --bare \
  --no-session-persistence \
  --output-format json \
  "prompt here"
```

| Flag | Why |
|------|-----|
| `-p` | Non-interactive print mode — sends prompt, prints response, exits |
| `--dangerously-skip-permissions` | Full autonomy — no tool approval prompts that would hang in headless mode |
| `--bare` | Strips CLAUDE.md, hooks, plugins, auto-memory, and skill discovery. Makes the executor deterministic — it only knows what the prompt and workspace files tell it |
| `--no-session-persistence` | Ephemeral — no disk state from executor sessions |
| `--output-format json` | Machine-parseable output for the orchestrator to read |

### Optional Flags

| Flag | When to use |
|------|-------------|
| `--model <model>` | Override the default model (e.g., `sonnet`, `opus`) |
| `--max-budget-usd <amount>` | Cap spending per invocation — useful to prevent runaway cost |
| `--allowedTools <tools>` | Constrain tools (e.g., `"Read Edit Write Glob Grep"` to prevent Bash usage) |
| `--append-system-prompt <prompt>` | Inject additional context without replacing safety instructions |
| `--add-dir <dirs>` | Grant access to directories outside cwd |

## Sandbox

Claude Code supports OS-level sandboxing (Apple Seatbelt on macOS, bubblewrap on Linux) — the same mechanism Codex uses. Combined with `--dangerously-skip-permissions`, this gives full autonomy within a confined box: the executor can act freely but writes are restricted to the workspace and network is controlled.

The orchestrator creates this file during setup at `.agent/claude-settings.json`:

```json
{
  "sandbox": {
    "enabled": true,
    "allowUnsandboxedCommands": false,
    "filesystem": {
      "allowWrite": ["."]
    }
  }
}
```

Then pass it with `--settings`:

```bash
claude -p \
  --dangerously-skip-permissions \
  --bare \
  --no-session-persistence \
  --output-format json \
  --settings .agent/claude-settings.json \
  "prompt here"
```

| Setting | Effect |
|---------|--------|
| `sandbox.enabled` | Enables OS-level sandboxing |
| `sandbox.allowUnsandboxedCommands: false` | Disables the escape hatch — all commands must run sandboxed |
| `sandbox.filesystem.allowWrite: ["."]` | Writes restricted to the project directory |

## When Claude is the Executor

Claude fills the executor role for UI tasks: component markup, styling, and wiring up interfaces that the logic executor exposed. Claude should never invent new interfaces — only consume what already exists in the notes.

## Claude as Executor

```bash
claude -p \
  --dangerously-skip-permissions \
  --bare \
  --no-session-persistence \
  --output-format json \
  "$(cat <<'EOF'
Read .agent/collab/{task-slug}/CONTEXT.md for project context.
Read .agent/collab/{task-slug}/tasks/{nn}-{name}.md for your specific task.

Previous task notes are available in .agent/collab/{task-slug}/notes/
if you need context on what was already built. Pay close attention to
exported interfaces — your job is to consume them, not reinvent them.

Implement the UI task:
- Wire up components using the interfaces, hooks, and utilities from the logic tasks
- Build markup and styling
- Do NOT create new business logic, state management, or data fetching
- If an interface you need doesn't exist in the notes, flag it — don't invent it

When done, write to .agent/collab/{task-slug}/notes/{nn}-{name}.md:
- What you implemented (concise)
- Components created/modified
- Which interfaces from logic tasks you consumed
- Any missing interfaces or gaps encountered
- Any open questions

Keep notes concise — bullet points, no prose.
EOF
)"
```

## Review

UI tasks only need orchestrator review — no external reviewer. The orchestrator reads `git diff` and evaluates:
- Does it match the task brief?
- Does it correctly consume the interfaces from logic tasks?
- No reinvented logic or duplicated state management

## Failure Handling

- On failure or timeout: retry the same prompt once
- If it fails again: flag the user
