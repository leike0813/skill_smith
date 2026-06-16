## ADDED Requirements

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
