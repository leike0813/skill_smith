## Why

`skill-smith` currently mentions subagents mainly as a condition for formal evaluation iteration. It does not provide general guidance for business delegation inside generated skills. Some skills can benefit from optional subagent delegation for parallel semantic work, but that delegation must be explicit, portable, and safe when the current environment does not support subagents.

## What Changes

- Add reference-backed guidance for optional subagent delegation.
- Require skills that use subagents to declare availability assumptions, payload/result protocols, batch splitting strategy, and a suggested delegation prompt.
- Keep subagent delegation as a horizontal optional pattern, not a new complexity tier or a hard runtime requirement.
- Clarify that subagents produce local results while the main agent remains responsible for aggregation, conflict handling, quality control, and user-facing output.

## Capabilities

### Modified Capabilities

- `skill-smith-meta-skill`: Adds guidance for designing optional subagent delegation in generated skills.

## Impact

- Adds `skill-smith/references/subagent-delegation.md`.
- Updates `skill-smith/SKILL.md` and core references for writing, architecture, and quality gates.
- Adds OpenSpec change artifacts only.
- Does not add subagent runners, dispatch scripts, batch-splitting scripts, or runtime dependencies.
