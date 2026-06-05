## Why

`skill-smith` currently emphasizes concise, current runtime instructions, but it does not explicitly forbid historical protocol notes. During skill updates, agents may preserve old contracts by adding compatibility text such as "old fields still work", "fallback to the previous path", or "do not use the former flow". Those notes waste context, keep obsolete behavior salient, and make future agents less certain about the current protocol.

## What Changes

- Add a current-state only constraint for generated, updated, and reviewed skills.
- Require final skill packages to remove historical protocol notes, migration explanations, fallback reminders, version comparisons, and old-field compatibility text.
- Update runtime guidance, writing guidance, quality gates, and the minimal template so the constraint applies to all skill shapes.
- Clarify that runtime state transitions and release-safety checks are still allowed; the prohibited content is historical protocol narration.

## Capabilities

### Modified Capabilities

- `skill-smith-meta-skill`: Adds a current-state only authoring and review constraint.

## Impact

- Updates `skill-smith/SKILL.md`.
- Updates core references for writing, review, and template cleanup.
- Adds OpenSpec change artifacts only.
- Does not add scripts, validators, dependencies, or runtime adapters.
