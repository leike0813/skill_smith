## 1. OpenSpec Artifacts

- [x] 1.1 Create change `draft-skill-smith` with the default `spec-driven` schema.
- [x] 1.2 Add proposal, spec, design, and task artifacts for `skill-smith-meta-skill`.

## 2. Skill Runtime Instructions

- [x] 2.1 Fill `skill-smith/SKILL.md` with frontmatter, mission, workflow, complexity tiers, responsibility boundaries, reference loading guide, and output contract.
- [x] 2.2 Ensure `SKILL.md` directly links every reference file with read timing.

## 3. Reference Documents

- [x] 3.1 Add `complexity-model.md`.
- [x] 3.2 Add `architecture-patterns.md`.
- [x] 3.3 Add `llm-script-boundary.md`.
- [x] 3.4 Add `state-machine-and-sqlite.md`.
- [x] 3.5 Add `io-schema-contracts.md`.
- [x] 3.6 Add initial author example analysis.

## 4. Validation

- [x] 4.1 Run `openspec validate draft-skill-smith`.
- [x] 4.2 Run `openspec status --change draft-skill-smith`.
- [x] 4.3 Check that all `skill-smith/references/*.md` files are linked from `skill-smith/SKILL.md`.
- [x] 4.4 Review representative acceptance scenarios for simple, medium, long-horizon, and automation-facing skills.

## 5. Runtime Authoring Workflow Strengthening

- [x] 5.1 Expand `SKILL.md` with operating modes, intake protocol, experience mining, complexity decision, drafting procedure, writing rules, output templates, and quality gates.
- [x] 5.2 Add `skill-writing-playbook.md` for frontmatter, description, body structure, examples, and anti-examples.
- [x] 5.3 Add `quality-gates.md` for final trigger, complexity, progressive disclosure, responsibility, schema, example, and safety checks.
- [x] 5.4 Strengthen existing references with upgrade/downgrade signals, minimum architecture acceptance criteria, script call format, stdout JSON templates, and author-example reuse boundaries.
- [x] 5.5 Re-run OpenSpec validation and artifact status.
- [x] 5.6 Re-check `SKILL.md` contains required runtime sections and links all references.

## 6. Lightweight Example Documents

- [x] 6.1 Replace the single author example analysis with lightweight pattern-oriented example documents.
- [x] 6.2 Add `example-simple-contract.md`.
- [x] 6.3 Add `example-interactive-evidence.md`.
- [x] 6.4 Add `example-gate-driven-writing.md`.
- [x] 6.5 Add `example-automation-sqlite.md`.
- [x] 6.6 Add `example-interactive-sqlite.md`.
- [x] 6.7 Update `SKILL.md` to link each example directly and forbid ordinary full-package reads.
- [x] 6.8 Update complexity, architecture, and quality references to point to the distilled examples.
- [x] 6.9 Re-run OpenSpec validation and check there are no stale runtime links to the old analysis document.

## 7. SKILL.md Template System

- [x] 7.1 Add a minimal annotated `SKILL.md` template.
- [x] 7.2 Add reference-backed, script-assisted, gate-driven, SQLite state-machine, and automation-facing extension templates.
- [x] 7.3 Update `SKILL.md` to select templates during drafting and link every template directly.
- [x] 7.4 Update the writing playbook with template selection, composition, and cleanup rules.
- [x] 7.5 Update quality gates for template fit and placeholder cleanup.
- [x] 7.6 Add OpenSpec requirements for complexity-selected `SKILL.md` authoring templates.
- [x] 7.7 Re-run OpenSpec validation and template link checks.

## 8. Gated Evaluation Iteration Lessons

- [x] 8.1 Add a distilled Anthropic skill-creator lessons reference.
- [x] 8.2 Update `SKILL.md` with lightweight validation versus formal evaluation iteration routing.
- [x] 8.3 Update output templates with validation and iteration planning fields.
- [x] 8.4 Update writing guidance for trigger optimization, lightweight prompts, and formal eval gate conditions.
- [x] 8.5 Update quality gates for user consent, subagent availability, and evaluable input/output checks.
- [x] 8.6 Add OpenSpec requirements and design rationale for gated evaluation iteration.
- [x] 8.7 Re-run OpenSpec validation and reference link checks.

## 9. OpenAI Skill Creator Lessons

- [x] 9.1 Add a distilled OpenAI skill-creator lessons reference.
- [x] 9.2 Update `SKILL.md` with resource and metadata tradeoff routing.
- [x] 9.3 Update architecture guidance with resource responsibility boundaries.
- [x] 9.4 Update writing guidance with degree-of-freedom calibration and context economy rules.
- [x] 9.5 Update quality gates for context bloat, optional `agents/openai.yaml`, and no-surprise checks.
- [x] 9.6 Add OpenSpec requirements and design rationale for resource selection and product metadata discipline.
- [x] 9.7 Re-run OpenSpec validation and reference link checks.

## 10. Community Meta-skill Lessons

- [x] 10.1 Add a distilled community meta-skill lessons reference.
- [x] 10.2 Update `SKILL.md` with lightweight source coverage, portability, wrapper, and release safety routing.
- [x] 10.3 Update writing guidance with source-backed authoring and portability checks.
- [x] 10.4 Update architecture guidance with wrapper skill adopt/extend/build decisions.
- [x] 10.5 Update quality gates for source coverage, product-specific extensions, semantic sanitization, and side-effect disclosure.
- [x] 10.6 Add OpenSpec requirements and design rationale for source-backed design and release safety.
- [x] 10.7 Re-run OpenSpec validation and reference link checks.
