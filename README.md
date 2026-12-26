# Codex Lean Mode

A lightweight coding workflow for Codex focused on scoped changes, efficient context use, and honest verification.

## Core rules

- Understand the requested outcome before editing.
- Inspect only relevant files and project instructions.
- Ask one focused question only when a critical detail is unclear.
- Prefer the simplest solution that fully solves the problem.
- Keep changes scoped; avoid unrelated refactors and dependencies.
- Follow existing project conventions.
- Verify changes with relevant tests or checks.
- Never claim a test passed unless it was actually run.
- State assumptions, risks, failures, and incomplete work clearly.
- Respect system, safety, user, and project requirements.

## Usage modes

The modes describe how aggressively to conserve time and context. They do not override higher-priority instructions or essential verification.

| Mode | Remaining usage | Behaviour |
|---|---:|---|
| Normal | 50–100% | Work normally; inspect sufficient context and run relevant checks. |
| Lean | Below 50% | Keep responses short, reuse results, avoid unnecessary reads and optional work, and run the smallest meaningful checks. |
| Critical | 5% or less | Stop optional work, preserve progress, finish or checkpoint the essential task, and report what remains. |

Use a visible remaining-usage indicator or an explicit host-provided signal only. Never infer remaining usage from token counts or treat remaining usage as percentage consumed.

## Codex Lean Agent plugin

The companion **Codex Lean Agent** plugin adds lifecycle hooks for session start, tool use, and session stop, plus local session-state recording.

- Hooks are intended to activate automatically when the plugin is installed and the host supports its hook format.
- Session metadata is stored locally under `~/.codex/lean-agent/session-state.json` (or the configured `CODEX_LEAN_AGENT_HOME`).
- Automatic mode detection currently depends on an explicit `CODEX_REMAINING_USAGE_PERCENT` environment value. If the host does not provide it, usage visibility is unavailable and the helper defaults to Normal.
- The current hooks observe and record lifecycle events. They do **not** block, rewrite, or directly control tool calls.
- State persistence does not by itself guarantee restoration of an unfinished task or automatic resumption.

Treat the plugin's mode reporting as experimental until automatic activation and usage-signal delivery have been verified in your Codex environment.

## Install the instruction-only workflow

For all Codex projects, add these instructions to `~/.codex/AGENTS.md`. For one repository or project only, use its root `AGENTS.md`.

The README alone does not activate instruction-only rules; Codex must load them from an instructions file. The companion plugin uses its own lifecycle hooks when installed.

## Priority

Higher-priority system, safety, user, and project instructions always take precedence. Efficiency never justifies unsafe changes or skipping essential verification.

## License

MIT — see [LICENSE](LICENSE).
