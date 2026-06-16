## 1. OpenSpec Artifacts

- [x] 1.1 Create change `subagent-write-capability-probe` with `spec-driven` schema.
- [x] 1.2 Add proposal, design, tasks, and spec delta artifacts.

## 2. Runtime Guidance

- [x] 2.1 Update `subagent-delegation.md` with `probe_path`, write-capability probe rules, prompt template changes, and failure handling.
- [x] 2.2 Update `SKILL.md` with write-capability probe routing and output template fields.
- [x] 2.3 Update writing guidance to require probe instructions when file delivery is preferred.
- [x] 2.4 Update quality gates to check for probe and stdout fallback.

## 3. Validation

- [x] 3.1 Run `openspec validate subagent-write-capability-probe`.
- [x] 3.2 Run `openspec status --change subagent-write-capability-probe`.
- [x] 3.3 Check that `subagent-delegation.md` remains directly linked from `SKILL.md`.
- [x] 3.4 Check that probe guidance remains generic and does not hard-code a domain workflow.
