# skill-smith-meta-skill Specification

## Purpose
TBD - created by archiving change draft-skill-smith. Update Purpose after archive.
## Requirements
### Requirement: Complexity-driven skill architecture

The skill-smith meta-skill SHALL classify each skill request by task complexity, interaction style, automation needs, state persistence needs, and output stability requirements before recommending a skill architecture.

#### Scenario: Simple contract skill
- **WHEN** the requested skill performs a narrow semantic transformation with stable input/output and little or no interaction
- **THEN** skill-smith SHALL recommend a lightweight `SKILL.md`-first design with explicit constraints, output schema, examples, and optional validation or formatting scripts rather than a SQLite state machine.

#### Scenario: Long-horizon workflow skill
- **WHEN** the requested skill has many dependent stages, must survive context compression, or requires resumable execution
- **THEN** skill-smith SHALL recommend a stateful design using a runtime source of truth, gate discipline, recovery views, and scripted rendering or validation.

### Requirement: Experience extraction before drafting

The skill-smith meta-skill SHALL treat user experience, successful workflows, failed attempts, and author-owned examples as primary source material before drafting a skill.

#### Scenario: User has prior workflow evidence
- **WHEN** the user provides previous sessions, example skills, failure notes, or working procedures
- **THEN** skill-smith SHALL extract reusable decisions, anti-patterns, output contracts, and validation rules from those sources before proposing file structure or writing instructions.

### Requirement: Reference-backed runtime guidance

The skill-smith meta-skill SHALL keep `SKILL.md` as the runtime router and move detailed design guidance into directly linked reference files with clear read timing.

#### Scenario: Agent needs architecture details
- **WHEN** the agent needs detailed guidance for scripts, schemas, SQLite state machines, or author examples
- **THEN** skill-smith SHALL direct the agent to the specific reference file for that design question instead of requiring all references to be read up front.

### Requirement: Lightweight illustrative examples

The skill-smith meta-skill SHALL provide distilled, pattern-oriented example documents instead of requiring agents to read full author-owned skill packages during ordinary design work.

#### Scenario: Agent needs an example pattern
- **WHEN** the agent needs concrete guidance for simple contracts, interactive evidence workflows, gate-driven writing, automation SQLite workflows, or interactive SQLite workflows
- **THEN** skill-smith SHALL route the agent to a lightweight illustrative example document that explains the architecture pattern, reusable rules, and non-copyable business details.

#### Scenario: Avoid copying author skills
- **WHEN** using author examples as design inspiration
- **THEN** skill-smith SHALL forbid copying original business workflows, full field tables, script source, or domain-specific content into the generated skill by default.

### Requirement: Executable authoring workflow

The skill-smith meta-skill SHALL provide a runnable authoring workflow in `SKILL.md`, not only an architecture taxonomy.

#### Scenario: Creating a new skill
- **WHEN** the user asks to create or draft a new skill
- **THEN** skill-smith SHALL guide the agent through operating mode selection, intake, experience mining, complexity decision, drafting, reference/script/schema design, and quality gates.

#### Scenario: Updating an existing skill
- **WHEN** the user asks to improve or update an existing skill
- **THEN** skill-smith SHALL require the agent to inspect the current skill structure and identify mismatches before proposing changes.

#### Scenario: Reviewing an existing skill
- **WHEN** the user asks to review or audit a skill
- **THEN** skill-smith SHALL output concrete findings, architecture fit, required fixes, optional improvements, and validation recommendations.

### Requirement: SKILL.md authoring templates

The skill-smith meta-skill SHALL provide complexity-selected `SKILL.md` authoring templates that help agents draft executable runtime instructions without overloading the main skill file.

#### Scenario: Drafting a simple skill
- **WHEN** the requested skill is a simple contract skill
- **THEN** skill-smith SHALL route the agent to the minimal `SKILL.md` template and avoid gate, SQLite, and other heavy extensions unless a concrete requirement justifies them.

#### Scenario: Drafting an extended skill
- **WHEN** the requested skill needs references, scripts, gates, SQLite state, or automation-facing contracts
- **THEN** skill-smith SHALL combine the minimal template with the smallest set of matching extension templates and require generated drafts to remove placeholders and authoring hints.

### Requirement: LLM and script responsibility boundary

The skill-smith meta-skill SHALL explicitly separate semantic responsibilities from deterministic responsibilities in every generated skill design.

#### Scenario: Semantic task could be scripted incorrectly
- **WHEN** a task requires meaning, judgment, summarization, evidence interpretation, prioritization, or user negotiation
- **THEN** skill-smith SHALL assign it to the LLM and forbid temporary scripts from replacing the semantic work.

#### Scenario: Deterministic task needs stability
- **WHEN** a task requires schema validation, gate calculation, database writes, deterministic extraction, output rendering, or machine-consumed formatting
- **THEN** skill-smith SHALL assign it to scripts or schemas and forbid the LLM from hand-assembling the authoritative artifact.

### Requirement: Automation-facing contracts

The skill-smith meta-skill SHALL require explicit input/output contracts for skills that are consumed by upstream or downstream automation.

#### Scenario: Skill output feeds another system
- **WHEN** a generated skill's output is intended for another agent, workflow, script, or external system
- **THEN** skill-smith SHALL require schema examples, enum lists, directory conventions, success/failure output shapes, and validation guidance.

### Requirement: Quality gates before completion

The skill-smith meta-skill SHALL require final quality gates before treating a skill design as complete.

#### Scenario: Skill draft is complete
- **WHEN** the agent has drafted or updated a skill design
- **THEN** skill-smith SHALL check trigger accuracy, complexity fit, progressive disclosure, LLM/script boundaries, I/O contracts, examples, failure modes, and safety/privacy concerns.

### Requirement: Gated evaluation iteration

The skill-smith meta-skill SHALL treat formal evaluation-feedback iteration as an optional, gated activity rather than a default authoring step.

#### Scenario: Formal evaluation is appropriate
- **WHEN** the user explicitly agrees to evaluation iteration, the environment can call subagents or an equivalent independent executor, and the required inputs are simulatable or available with evaluable outputs
- **THEN** skill-smith SHALL allow recommending formal with-skill/baseline evaluation iteration.

#### Scenario: Formal evaluation is not appropriate
- **WHEN** any of user consent, subagent or independent executor availability, or evaluable input/output conditions is missing
- **THEN** skill-smith SHALL avoid recommending a formal eval loop and instead provide lightweight acceptance prompts, human review checklists, trigger-query suggestions, or requests for missing sample inputs and evaluation criteria.

### Requirement: Resource selection and product metadata discipline

The skill-smith meta-skill SHALL guide agents to choose only resources and product-specific metadata that have concrete runtime or interface value.

#### Scenario: Skill does not need extra resources
- **WHEN** a simple skill can be executed from `SKILL.md` alone
- **THEN** skill-smith SHALL avoid recommending scripts, references, assets, README-style documents, or product metadata unless a concrete need justifies them.

#### Scenario: Skill needs OpenAI/Codex product metadata
- **WHEN** the target environment needs Codex UI metadata, a default prompt, or tool dependency metadata
- **THEN** skill-smith SHALL treat `agents/openai.yaml` as optional product-specific metadata and require it to match the skill's `SKILL.md` capabilities rather than replacing runtime instructions.

#### Scenario: Skill has fragile or open-ended behavior
- **WHEN** the task is fragile, deterministic, machine-facing, or high-risk
- **THEN** skill-smith SHALL recommend lower degrees of freedom through scripts, schemas, gates, or explicit contracts; otherwise it SHALL preserve LLM semantic freedom for open-ended tasks.

### Requirement: Source-backed design and release safety

The skill-smith meta-skill SHALL support lightweight source coverage checks, portability-aware metadata decisions, wrapper skill decisions, and release safety checks when they are relevant to the requested skill.

#### Scenario: Design depends on prior material
- **WHEN** a skill request depends on user experience, existing skills, failure records, upstream documents, or third-party tool behavior
- **THEN** skill-smith SHALL identify covered sources, key gaps, uncertainty, and decisions that still need user confirmation before presenting the design as settled.

#### Scenario: Skill needs product-specific fields
- **WHEN** a generated skill needs product metadata, hooks, tool permissions, model/context settings, or similar provider-specific fields
- **THEN** skill-smith SHALL treat those fields as optional extensions and require the portable `SKILL.md` core to remain complete without them.

#### Scenario: Skill is prepared for sharing or migration
- **WHEN** a skill is intended to be public, shared, or moved into another environment, or it contains scripts, external services, or product-specific metadata
- **THEN** skill-smith SHALL require semantic sanitization, side-effect review, dependency review, and no-surprise disclosure of permissions and external behavior.

#### Scenario: Skill wraps a third-party tool
- **WHEN** a skill request arises from CLI, API, MCP, plugin, or local tool usage experience
- **THEN** skill-smith SHALL require an adopt/extend/build decision and avoid defaulting to a new heavy wrapper skill unless the tool workflow itself is the stable reusable capability.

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

### Requirement: Subagent write-capability probing

The skill-smith meta-skill SHALL require generated skills that prefer subagent file result delivery to include prompt-level write-capability probing and stdout fallback.

#### Scenario: Subagent result file is preferred
- **WHEN** skill-smith designs a skill that asks subagents to write delegated results to files
- **THEN** it SHALL require the delegation payload or prompt to provide a probe path and instruct the subagent to test write capability before producing the result.

#### Scenario: Subagent cannot write files
- **WHEN** a subagent write-capability probe fails
- **THEN** the generated skill SHALL require the subagent to return the same result structure through stdout rather than blocking or returning an incomplete status.

#### Scenario: Probe succeeds but result file is missing
- **WHEN** a subagent reports file delivery but the main agent cannot find or parse the result file
- **THEN** the generated skill SHALL require the main agent to request stdout resubmission, retry the batch, or process the batch serially.

#### Scenario: Probe artifact cleanup
- **WHEN** a subagent creates a probe file
- **THEN** the generated skill SHALL treat cleanup as best effort and SHALL NOT allow cleanup failure to block delivery of the business result.

