## Context

Subagents can help when a skill has many independent semantic units, but agent environments do not uniformly support subagent delegation. Subagents also share the workspace rather than the main agent's context, so robust delegation needs file-based payloads and explicit result handling.

## Goals / Non-Goals

**Goals:**

- Make subagent delegation optional and environment-gated.
- Define payload, result, prompt, and batch-splitting expectations.
- Encourage script-based batch splitting when deterministic splitting is stable and useful.
- Preserve the main agent's responsibility for final synthesis and authoritative state.

**Non-Goals:**

- Do not add a subagent runner or scheduler.
- Do not make subagent availability a hard requirement for any generated skill.
- Do not replace the existing gated formal evaluation iteration guidance.
- Do not let subagents directly write authoritative state, advance gates, or generate final machine-consumed artifacts.

## Decisions

1. **Use a new reference file.**
   - Rationale: delegation has enough detail for payloads, prompts, batch splitting, and failure handling. Keeping it in `SKILL.md` would bloat the runtime controller.
   - Alternative considered: add a short paragraph only. Rejected because generated skills need concrete prompt and file-protocol guidance.

2. **Treat delegation as a horizontal pattern.**
   - Rationale: subagent delegation can apply to simple batch review, reference-backed analysis, script-assisted workflows, or long-horizon skills. It is not a separate complexity tier.
   - Alternative considered: create a new complexity level. Rejected because delegation is an execution strategy, not task thickness.

3. **Make batch splitting strategy business-dependent.**
   - Rationale: simple uniform work can be split by the main agent, while complex or large batches benefit from deterministic scripts.
   - Alternative considered: require main-agent splitting for all delegation. Rejected because stable script splitting is more reproducible when the business shape allows it.

4. **Require stdout fallback for subagent results.**
   - Rationale: some subagents may not have file write permissions even when they can read workspace files.
   - Alternative considered: require result files only. Rejected because it would make delegation brittle across agent environments.

## Risks / Trade-offs

- **Risk: Generated skills overuse subagents.** → Mitigation: only recommend delegation for parallel independent semantic work and keep it optional.
- **Risk: Subagents receive insufficient context.** → Mitigation: require file-based payloads with task goal, input paths, constraints, expected shape, and stop conditions.
- **Risk: Subagents mutate authoritative state.** → Mitigation: reserve gate advancement, SQLite writes, renderer output, and final decisions for the main agent or scripts.
- **Risk: Batch splitting becomes inconsistent.** → Mitigation: prefer scripts for stable complex splitting and require explicit manual splitting principles otherwise.
