## Context

The repository contains the draft `skill-smith/SKILL.md`, public meta-skill references in `references/meta-skills/`, and five author-owned skill examples used as source material for distilled design notes. Those examples demonstrate a spectrum from a simple contract skill (`tag-regulator`) to long-horizon SQLite/state-machine skills (`literature-digest`, `review-master`), but the runtime skill should depend on lightweight pattern notes rather than requiring agents to read the full original packages.

## Goals / Non-Goals

**Goals:**

- Draft a usable first version of `skill-smith` that helps agents choose how thick a skill should be before writing it.
- Encode the author's design philosophy: simple skills stay light; medium skills use clear stages and scripts; long-horizon skills use durable state, gates, schemas, and renderers.
- Keep `SKILL.md` concise enough to serve as a router while placing detailed design guidance in references.

**Non-Goals:**

- Do not implement `skill-smith` runtime scripts in this change.
- Do not copy the full content of author example skills into `skill-smith`.
- Do not modify the author example submodules or public meta-skill references.

## Decisions

1. **Use a reference-backed skill rather than a single long `SKILL.md`.**
   - Rationale: the target topic spans complexity classification, architecture patterns, schemas, SQLite workflows, and example analysis. Keeping all details inline would make the skill expensive to load.
   - Alternative considered: a single comprehensive `SKILL.md`. Rejected because it would obscure the decision flow and duplicate reference material.

2. **Make complexity classification the first mandatory step.**
   - Rationale: the author's central design insight is that skill architecture must match task thickness. This prevents over-engineering simple tasks and under-engineering long workflows.
   - Alternative considered: start from folder anatomy. Rejected because folder anatomy is downstream of architecture choice.

3. **Describe script/gate/SQLite patterns without adding `skill-smith` scripts.**
   - Rationale: first release should be a meta-design skill. It should teach when generated skills need scripts, not introduce its own runtime surface before there is a proven need.
   - Alternative considered: include a classifier or validator script immediately. Deferred until real use reveals stable validation rules.

4. **Use author examples as named design anchors.**
   - Rationale: the examples encode practical tradeoffs better than abstract advice. They also make the meta-skill personal and opinionated.
   - Alternative considered: rely only on public meta-skill best practices. Rejected because that would lose the author's distinctive philosophy.

5. **Make `SKILL.md` an executable authoring controller, not only a reference index.**
   - Rationale: the meta-skill itself must follow the design principles it teaches. A thin index would force future agents to infer mode selection, intake, drafting procedure, and output shape.
   - Alternative considered: keep the main file short and place authoring workflow in references. Rejected because the first action, mode routing, and final output contract must be visible at runtime immediately after trigger.

6. **Add writing and quality references instead of runtime scripts.**
   - Rationale: the next gap is instruction quality, not deterministic computation. `skill-writing-playbook.md` and `quality-gates.md` provide concrete authoring and review protocols without adding unproven runtime surface.
   - Alternative considered: add validator scripts now. Deferred because the stable checks are still mostly semantic and should be validated through use first.

7. **Distill author examples into lightweight illustrative documents.**
   - Rationale: copying whole author skills into the runtime package would be heavy, waste context, and risk freezing agent behavior around domain-specific workflows. Pattern-oriented notes preserve the architectural lessons while avoiding full-package reads.
   - Alternative considered: keep a single author example analysis file. Rejected because it becomes a shallow index and does not route agents by the specific design problem they are solving.

8. **Add SKILL.md templates as references rather than assets or scripts.**
   - Rationale: templates contain semantic writing prompts that agents should read, adapt, and clean up. They are not output assets to copy blindly and do not require deterministic runtime code.
   - Alternative considered: store templates under `assets/`. Rejected because assets are less suited for progressive reading and semantic authoring guidance.

9. **Absorb Anthropic evaluation lessons behind a formal eval gate.**
   - Rationale: realistic prompts, user feedback, trigger evals, and baseline comparison are valuable, but formal evaluation is only trustworthy when the user agrees, an independent executor is available, and outputs can be judged.
   - Alternative considered: make eval iteration the default after every draft. Rejected because it would overburden simple skills and create false rigor when subagents or evaluable outputs are unavailable.

10. **Absorb OpenAI/Codex resource discipline without adopting its scaffolding as a runtime dependency.**
   - Rationale: OpenAI's skill creator has useful guidance on context economy, degrees of freedom, resource responsibilities, optional UI metadata, and validation awareness. These should inform architecture decisions without forcing every generated skill through a specific init or validation script.
   - Alternative considered: require OpenAI `init_skill.py`, `quick_validate.py`, or `agents/openai.yaml` for all skills. Rejected because those are environment-specific and would overfit `skill-smith` to one product surface.

11. **Absorb remaining meta-skill lessons only as shared design principles.**
   - Rationale: other public meta-skills contain useful ideas about source coverage, portable metadata, wrapper skills, and release safety. These improve `skill-smith` only when distilled into compact, cross-skill checks.
   - Alternative considered: import validator/scanner scripts, full platform schemas, multi-reviewer workflows, or detailed security report formats. Rejected because that would make `skill-smith` too heavy and distract from architecture selection.

## Risks / Trade-offs

- **Risk: The skill becomes too theoretical.** → Mitigation: include concrete classification outputs, file layout patterns, and example-derived rules.
- **Risk: The SQLite pattern is over-applied.** → Mitigation: make SQLite a high-complexity recommendation only when resumability, long-stage dependencies, or stable render outputs require it.
- **Risk: References drift from `SKILL.md`.** → Mitigation: every reference file must be directly linked from `SKILL.md` with an explicit read trigger.
- **Risk: Agents use scripts to avoid semantic work.** → Mitigation: make LLM/script responsibility boundaries a first-class section and reference document.
- **Risk: Main file becomes too abstract to execute.** → Mitigation: include operating modes, intake protocol, experience mining, drafting procedure, output templates, and quality gates in `SKILL.md`.
- **Risk: Example documents become templates to copy.** → Mitigation: each example includes `Do Not Copy` guidance and focuses on reusable architecture rules rather than business fields or script source.
- **Risk: Generated skills retain template scaffolding.** → Mitigation: template cleanup is required in the writing playbook and quality gates.
- **Risk: Evaluation workflow becomes performative.** → Mitigation: formal eval iteration requires explicit user consent, subagent or independent executor availability, and evaluable inputs/outputs; otherwise use lightweight acceptance scenarios.
- **Risk: Product metadata becomes hidden runtime instruction.** → Mitigation: `agents/openai.yaml` is treated as optional UI/dependency metadata and must remain consistent with `SKILL.md`.
- **Risk: Context bloat from auxiliary files.** → Mitigation: quality gates reject README-style docs, empty resource directories, oversized unrouted references, and content without runtime value.
- **Risk: Community meta-skill lessons turn into a broad literature survey.** → Mitigation: keep one short distilled reference focused on source-backed design, portability, release safety, and wrapper decisions; do not require original meta-skill packages at runtime.

## Migration Plan

No migration is required. This change adds a new skill package and OpenSpec artifacts only.

## Open Questions

- None for the first version. Runtime helper scripts may be considered after observing repeated `skill-smith` use.
