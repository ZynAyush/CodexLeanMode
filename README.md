# Codex Lean Mode

A set of practical rules for keeping Codex focused, limiting unnecessary work, and checking changes before calling them done.

## Working rules

- Be clear about the requested result before changing anything.
- Read the files and project instructions that matter to the task. Avoid scanning the whole repository without a reason.
- Ask one direct question if an important detail is missing.
- Choose the simplest approach that solves the problem.
- Keep edits focused. Don't add dependencies or refactor unrelated code unless the task calls for it.
- Follow the project's existing structure and conventions.
- Run the checks that are relevant to the change.
- Don't say a test passed unless it was actually run.
- Be clear about assumptions, problems, risks, and anything left unfinished.
- Follow system, safety, user, and project instructions.

## Usage modes

These modes help decide how much time and context to spend. They don't override higher-priority instructions or remove the need for essential checks.

| Mode | Remaining usage | What to do |
|---|---:|---|
| Normal | 50–100% | Work as usual. Read enough context and run the checks the task needs. |
| Lean | Below 50% | Keep updates brief, reuse what has already been learned, skip optional work, and run the smallest useful checks. |
| Critical | 5% or less | Drop optional tasks. Finish or checkpoint the essential work, then report what is still outstanding. |

Only use a visible remaining-usage indicator or an explicit signal supplied by the host. Don't estimate usage from token counts, and don't confuse remaining usage with usage consumed.

## Codex Lean Agent plugin

The companion **Codex Lean Agent** plugin adds lifecycle hooks for session start, tool use, and session stop. It also records local session state.

- The hooks are designed to activate when the plugin is installed in a host that supports its hook format.
- Session metadata is stored at `~/.codex/lean-agent/session-state.json`, or under the directory set by `CODEX_LEAN_AGENT_HOME`.
- Automatic mode detection currently requires the host to provide `CODEX_REMAINING_USAGE_PERCENT`. If that value isn't available, usage visibility is unavailable and the helper defaults to Normal.
- The hooks currently observe and record lifecycle events. They don't block, rewrite, or control tool calls.
- Saving session state does not guarantee that an unfinished task will be restored or resumed automatically.

Mode reporting should be treated as experimental until hook activation and delivery of the usage signal have been confirmed in your Codex environment.

## Install the instruction-only workflow

To use these rules across your Codex projects, add them to `~/.codex/AGENTS.md`. To apply them to a single project, put them in that project's root `AGENTS.md`.

A README doesn't load instructions by itself. Codex needs to read them from an instructions file. The companion plugin uses its own lifecycle hooks when installed.

## Instruction priority

System, safety, user, and project instructions take priority over this workflow. Saving time is not a reason to make unsafe changes or skip checks that matter.

## License

MIT. See [LICENSE](LICENSE).
