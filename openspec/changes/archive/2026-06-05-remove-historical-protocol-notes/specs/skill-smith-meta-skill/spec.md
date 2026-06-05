## ADDED Requirements

### Requirement: Current-state only skill instructions

The skill-smith meta-skill SHALL require generated, updated, and reviewed skills to present only the current effective protocol, without historical protocol notes, migration explanations, fallback reminders, old-field compatibility text, or version comparisons.

#### Scenario: Updating an existing skill contract
- **WHEN** a user asks to update fields, commands, directories, scripts, schemas, or output contracts in an existing skill
- **THEN** skill-smith SHALL require the final skill instructions to describe the current contract directly and remove old-contract compatibility notes.

#### Scenario: Removing obsolete behavior
- **WHEN** a user asks to remove or replace an old workflow, field, command, or protocol
- **THEN** skill-smith SHALL remove that obsolete behavior from the final skill rather than adding reminders about not using the old behavior.

#### Scenario: Compatibility is still required externally
- **WHEN** an old runner, caller, or upstream workflow still needs compatibility
- **THEN** skill-smith SHALL recommend handling compatibility through an external adapter, upstream conversion, or separate migration task rather than writing fallback behavior into the skill runtime instructions.

#### Scenario: Reviewing existing skill content
- **WHEN** skill-smith reviews a skill that contains historical protocol notes, migration explanations, fallback reminders, old-field compatibility text, or version comparisons
- **THEN** skill-smith SHALL classify those notes as required fixes and recommend rewriting them into the current effective protocol.

#### Scenario: Runtime state transition language
- **WHEN** a skill uses state machines, gates, resume protocols, or release-safety checks
- **THEN** skill-smith SHALL allow runtime state transition and environment-transfer language as long as it does not describe historical protocol compatibility or obsolete versions.
