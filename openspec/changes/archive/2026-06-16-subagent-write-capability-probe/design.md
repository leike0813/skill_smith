## Context

Subagents may share a workspace with the main agent but have different write permissions. If a prompt only says "write the result file if possible", the subagent may guess incorrectly or fail without returning usable output. A probe gives the subagent a concrete, local decision procedure.

## Goals / Non-Goals

**Goals:**

- Make write capability detection explicit in delegation prompts.
- Preserve file delivery as the preferred result path when writing works.
- Preserve stdout delivery as a structurally equivalent fallback.
- Let the main agent recover by writing stdout results itself when possible.

**Non-Goals:**

- Do not add a runtime probe script.
- Do not require subagent delegation for any skill.
- Do not require a specific filesystem path such as `/tmp`; generated skills should provide a suitable `probe_path`.

## Decisions

1. **Use a prompt-level probe rather than a script.**
   - Rationale: the issue is inside the delegated subagent environment; the subagent must test its own write ability.
   - Alternative considered: main agent probes once before delegation. Rejected because subagent permissions may differ from the main agent.

2. **Represent the probe path in the payload.**
   - Rationale: the main agent controls workspace layout and can choose a safe temporary path near the output directory.
   - Alternative considered: hard-code `/tmp`. Rejected because not all environments expose or permit the same temp locations.

3. **Treat probe cleanup as best effort.**
   - Rationale: inability to remove a temporary probe file should not block returning the actual result.
   - Alternative considered: require cleanup success. Rejected because it adds another failure point unrelated to the business output.

## Risks / Trade-offs

- **Risk: Probe files clutter the workspace.** → Mitigation: use a dedicated `probe_path` and make cleanup best effort.
- **Risk: Probe succeeds but final write fails.** → Mitigation: main agent still validates file existence and can request stdout resubmission or process serially.
- **Risk: Probe guidance becomes domain-specific.** → Mitigation: keep the reference generic and require generated skills to adapt only paths and result shape.
