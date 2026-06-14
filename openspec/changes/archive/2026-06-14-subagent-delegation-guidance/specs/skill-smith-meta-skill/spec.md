## ADDED Requirements

### Requirement: Optional subagent delegation design

The skill-smith meta-skill SHALL guide optional subagent delegation for generated skills that contain parallelizable, independent semantic work, including availability checks, file-based payloads, result collection, batch splitting strategy, delegation prompts, and non-delegation alternatives.

#### Scenario: Skill has parallel semantic units
- **WHEN** a requested skill has multiple independent semantic units that can be processed in parallel
- **THEN** skill-smith SHALL allow recommending subagent delegation as an optional path, while requiring a serial main-agent path when subagents are unavailable.

#### Scenario: Generated skill delegates subagent work
- **WHEN** skill-smith designs a skill that may delegate work to subagents
- **THEN** it SHALL require the generated skill to state the availability premise, provide a suggested delegation prompt, define file-based payloads, and define result collection through result files or stdout fallback.

#### Scenario: Batch splitting strategy is needed
- **WHEN** delegated work must be split into batches
- **THEN** skill-smith SHALL choose a splitting strategy based on business complexity, unit uniformity, reproducibility needs, and script feasibility, preferring deterministic scripts when they can reliably generate batch payloads.

#### Scenario: Manual batch splitting is used
- **WHEN** batch splitting is performed by the main agent rather than a script
- **THEN** skill-smith SHALL require explicit splitting principles, target batch size, balancing criteria, grouping or ordering basis, and dependency boundary handling.

#### Scenario: Subagent result is produced
- **WHEN** a subagent completes a delegated batch
- **THEN** the main agent SHALL remain responsible for validating, merging, resolving conflicts, and producing the final user-facing output or authoritative artifact.

#### Scenario: Authoritative state exists
- **WHEN** the generated skill uses gates, SQLite state, renderers, or machine-consumed final artifacts
- **THEN** skill-smith SHALL forbid subagents from directly advancing gates, writing authoritative state, or producing final machine-consumed artifacts.
