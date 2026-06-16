## Why

Subagent delegation currently supports both result files and stdout fallback, but the generated prompt guidance does not explicitly tell a subagent how to decide whether it can write files. Some subagent environments can read shared workspace files but cannot write result files. A lightweight write-capability probe makes delivery behavior explicit and avoids silent missing-result failures.

## What Changes

- Add write-capability probe guidance to subagent delegation.
- Require delegation prompts to ask subagents to probe write access before choosing file delivery or stdout delivery.
- Extend payload guidance with a `probe_path` for temporary write testing.
- Keep stdout as the required fallback when file writing is unavailable.

## Capabilities

### Modified Capabilities

- `skill-smith-meta-skill`: Refines optional subagent delegation with write-capability probing before file result delivery.

## Impact

- Updates `skill-smith/references/subagent-delegation.md`.
- Updates `skill-smith/SKILL.md`, `skill-writing-playbook.md`, and `quality-gates.md`.
- Adds OpenSpec change artifacts only.
- Does not add scripts, subagent runners, or filesystem probing utilities.
