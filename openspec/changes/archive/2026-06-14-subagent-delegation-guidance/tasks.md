## 1. OpenSpec Artifacts

- [x] 1.1 Create change `subagent-delegation-guidance` with `spec-driven` schema.
- [x] 1.2 Add proposal, design, tasks, and spec delta artifacts.

## 2. Subagent Delegation Guidance

- [x] 2.1 Add `skill-smith/references/subagent-delegation.md`.
- [x] 2.2 Document availability checks, file payloads, result file/stdout returns, batch splitting, delegation prompt, and failure handling.
- [x] 2.3 Clarify that subagent delegation is optional and not a formal evaluation replacement.

## 3. Runtime And Reference Updates

- [x] 3.1 Update `skill-smith/SKILL.md` with subagent delegation routing, writing rules, output template fields, and reference loading guide entry.
- [x] 3.2 Update `skill-writing-playbook.md` with delegation prompt writing rules.
- [x] 3.3 Update `quality-gates.md` with subagent delegation review checks.
- [x] 3.4 Update `architecture-patterns.md` with Subagent-assisted Delegation as a horizontal pattern.

## 4. Validation

- [x] 4.1 Run `openspec validate subagent-delegation-guidance`.
- [x] 4.2 Run `openspec status --change subagent-delegation-guidance`.
- [x] 4.3 Check that `subagent-delegation.md` is directly linked from `SKILL.md`.
- [x] 4.4 Check that no unlinked references were added.
- [x] 4.5 Check acceptance scenarios for unavailable subagents, stdout fallback, script-based splitting, and main-agent final responsibility.
