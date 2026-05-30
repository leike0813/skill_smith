## Why

`skill-smith` needs to encode a personal skill-authoring philosophy rather than copy a generic skill-creator template. The project now has both public meta-skill references and five author-owned skills that demonstrate different complexity levels, so the change can turn those examples into a reusable meta-skill.

## What Changes

- Add a new `skill-smith` meta-skill that helps agents analyze a target skill request, choose the correct architecture thickness, and draft a skill package from user experience and prior artifacts.
- Add reference-backed design guidance for complexity classification, architecture patterns, LLM/script responsibility boundaries, SQLite state-machine workflows, I/O schema contracts, and lightweight illustrative examples.
- Add distilled meta-skill lessons for source-backed design, portable core versus product-specific extensions, wrapper skill decisions, and release safety checks.
- Keep the first version script-free: scripts, gates, SQLite runtimes, schemas, and validators are described as patterns to design into generated skills, not implemented as `skill-smith` runtime code.

## Capabilities

### New Capabilities

- `skill-smith-meta-skill`: Creates and updates skills by selecting an appropriate architecture based on task complexity, interaction needs, automation contracts, and long-horizon reliability requirements.

### Modified Capabilities

- None.

## Impact

- Adds `skill-smith/SKILL.md` and `skill-smith/references/*.md`.
- Adds OpenSpec change artifacts under `openspec/changes/draft-skill-smith/`.
- Does not add dependencies, runtime scripts, generated assets, or changes to the author example submodules.
