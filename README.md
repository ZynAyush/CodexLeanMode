# Codex Lean Mode

A small skill that keeps Codex responses and development workflows economical when the available usage budget is running low.

## What it does

When the available Codex usage indicator shows that more than half of the current allowance has been used, or a low-usage warning appears, the skill switches to a compact working style:

- Keep responses direct and short.
- Skip introductions, recaps, and unnecessary narration.
- Make the requested change instead of explaining obvious implementation details.
- Reuse relevant context and avoid rereading unchanged files without a reason.
- Ask only questions that are necessary to proceed.
- Report blockers and verification results in a few words.
- Preserve accuracy, safety checks, and essential testing.

The skill does not measure or control account usage. It responds to usage information that Codex makes available in the session.

## Install

Copy the `skills/codex-lean-mode` folder into your Codex skills directory, then start a new session or reload skills if your setup supports it.

## Use

The skill activates when usage is visibly above the halfway point or when a low-usage warning is shown. Otherwise, Codex can use its normal response style.

## License

MIT. See [LICENSE](LICENSE).
