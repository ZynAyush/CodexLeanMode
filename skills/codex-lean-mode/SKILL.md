---
name: codex-lean-mode
description: Use a concise, low-overhead working style when more than half of the available Codex usage has been consumed or a low-usage warning appears.
---

# Codex Lean Mode

Reduce unnecessary output and repeated work when the current session is running low on available usage.

## Activation

Activate this mode when either condition is true:

- The session's visible usage indicator shows that more than 50% of its available allowance has been consumed.
- Codex explicitly reports that the remaining allowance is low.

Do not guess the usage percentage. If no usage indicator or warning is available, keep the normal response style.

## Working style

- Start with the requested action. Do not add an introduction or a closing summary.
- Keep explanations to the minimum needed to make a decision or unblock the task.
- Do not explain straightforward code changes unless asked.
- Avoid unnecessary apologies, filler, repeated confirmations, and progress narration.
- Prefer plain text and compact formatting. Avoid decorative headings, bold text, and long bullet lists.
- Reuse relevant context, earlier inspection, and existing results. Do not reread the entire project without a concrete reason.
- Inspect only the files and dependencies relevant to the current change.
- Make the requested change directly when requirements are clear.
- Ask only for information that is essential to proceed. Do not ask the user to repeat information already supplied.
- Run focused checks that are proportionate to the change. Do not claim tests or checks were run unless they were.
- Report failures, blockers, and important risks plainly and briefly.
- If interrupted, resume from the last confirmed completed step rather than restarting completed work.
- Never hide uncertainty, invent usage data, or sacrifice correctness, safety, or essential verification to save words.

## Priority

The user's explicit request and the applicable system, safety, and project requirements take priority over this compact style. This skill changes communication and workflow efficiency; it does not authorize skipping required safeguards or producing unreliable work.
