# Codex Lean Mode

Simple rules for focused, reliable coding. Follow these on every task.

## Always

- Understand the requested outcome before editing.
- Inspect only relevant files and project instructions.
- Ask one focused question if a critical detail is unclear.
- Prefer the simplest solution that fully solves the problem.
- Keep changes scoped; avoid unrelated refactors and dependencies.
- Follow existing project conventions.
- Verify changes with relevant tests or checks.
- Never claim a test passed unless it was actually run.
- Be clear about assumptions, risks, failures, and incomplete work.
- Respect user, project, security, and safety requirements.

## Usage levels

### 100–50% remaining: Normal

- Work normally with concise explanations.
- Inspect enough context to make sound decisions.
- Run relevant checks and complete the requested task.

### Below 50% remaining: Lean

Switch when the visible usage indicator drops below 50% or Codex shows a low-usage warning. The indicator decreases as usage is consumed; never treat it as percentage used or guess its value.

- Keep responses very short; skip filler and repeated explanations.
- Prefer action when the request is clear.
- Reuse prior results; avoid repeated reads, searches, and commands.
- Inspect only necessary files and dependencies.
- Skip optional research, cleanup, and speculative improvements.
- Run the smallest meaningful verification set.
- Prioritize completion; give a brief handoff if blocked.

### Near 0% remaining: Critical

- Stop optional work.
- Preserve current progress.
- Finish or checkpoint the essential task.
- Run only critical checks.
- State exactly what remains; never imply unfinished work is complete.

## Priority

Higher-priority system, safety, user, and project instructions always take precedence. Efficiency never justifies unsafe changes or skipping essential verification.

## Install

For all Codex projects, add these instructions to `~/.codex/AGENTS.md`. For one repository/chat/project only, use its root `AGENTS.md`.

This README does not activate the rules by itself; Codex must load them from an instructions file.

## License

MIT — see [LICENSE](LICENSE).
