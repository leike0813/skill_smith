## Context

Skill instructions are loaded as runtime guidance. Historical protocol notes are harmful in that context because they keep obsolete behavior visible and invite agents to reason about transitions instead of following the current contract.

## Goals / Non-Goals

**Goals:**

- Make "current-state only" a first-class skill authoring rule.
- Ensure update and review workflows treat historical protocol notes as required fixes.
- Keep the rule semantic, not keyword-only, so state-machine transitions and release-safety checks remain valid.

**Non-Goals:**

- Do not add a scanner, linter, validator, or automatic rewrite tool.
- Do not remove legitimate runtime state transition language.
- Do not remove release or sharing safety checks that use "migration" in the sense of moving a skill to another environment.

## Decisions

1. **Place the rule in core runtime guidance instead of a new reference.**
   - Rationale: this is a universal authoring constraint, so agents should see it without opening another file.
   - Alternative considered: add a dedicated reference. Rejected because the topic is small and high-frequency.

2. **Treat violations as required fixes.**
   - Rationale: old-protocol notes are not style issues; they alter future agent behavior by keeping invalid choices in context.
   - Alternative considered: mention it only in writing style guidance. Rejected because review/update workflows need a hard quality gate.

3. **Keep compatibility outside the skill runtime.**
   - Rationale: if an old runner or caller must be supported, the adapter belongs upstream or outside the skill package. The skill should state the current input/output contract.
   - Alternative considered: document compatibility fallback inside the skill. Rejected because it preserves obsolete behavior in the agent's active instructions.

## Risks / Trade-offs

- **Risk: Over-removing legitimate state-machine language.** → Mitigation: explicitly allow runtime state transitions, gate progress, resume protocols, and release-safety checks.
- **Risk: Compatibility needs are ignored.** → Mitigation: route compatibility to external adapters, upstream transforms, or separate migration tasks rather than skill runtime instructions.
- **Risk: Keyword checks produce false positives.** → Mitigation: use keyword checks only as review signals; the actual rule is semantic.
