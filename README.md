# Skill Smith

`skill-smith` is a meta-skill for designing, reviewing, and improving agent skills. It helps an agent turn user experience, working procedures, debugging sessions, and failure records into reusable skills with the right amount of structure.

The core idea is simple: choose the lowest skill thickness that is still reliable. A single-action skill should stay lightweight. A long-running, automation-facing, or weak-model-friendly workflow may need references, scripts, gates, schemas, or a SQLite-backed state machine.

## Repository Layout

```text
.
├── skill-smith/
│   ├── SKILL.md
│   └── references/
├── openspec/
│   └── specs/skill-smith-meta-skill/spec.md
├── docs/
│   └── meta-skill-analysis.md
└── references/
    ├── author_skills/
    └── meta-skills/
```

- `skill-smith/SKILL.md`: runtime controller for the meta-skill.
- `skill-smith/references/`: progressive-disclosure guidance, examples, quality gates, and templates.
- `openspec/specs/skill-smith-meta-skill/spec.md`: active OpenSpec requirements.
- `docs/meta-skill-analysis.md`: analysis notes from public and local meta-skill references.
- `references/`: source material used to distill the design principles; ordinary runtime use should read the distilled `skill-smith/references/` files instead.

## What This Skill Helps Design

- lightweight prompt-style skills
- reference-backed skills
- script-assisted skills
- gate-driven workflows
- SQLite state-machine skills
- automation-facing skills with stable input/output contracts
- wrapper skills around tools or workflows
- skill reviews and quality gates

## Design Principles

- Start from the user's real task and experience, not from a folder template.
- Classify task complexity before choosing files or architecture.
- Keep `SKILL.md` executable: it must tell the next agent what to do first.
- Put long details in directly linked references with clear read timing.
- Separate LLM semantic work from deterministic script work.
- Make machine-facing outputs stable with schemas, examples, and validation.
- Keep final skill instructions current-state only: no historical protocol notes, version comparisons, or compatibility reminders.

## Using The Skill

Open `skill-smith/SKILL.md` first. It routes the agent to the specific reference needed for the current design problem.

Typical requests:

```text
Create a skill from this workflow.
Review this existing skill.
Turn this debugging session into a reusable skill.
Design a long-running SQLite-backed skill.
Add an automation-facing JSON contract to this skill.
```

## Validation

Validate the OpenSpec state with:

```bash
openspec validate skill-smith-meta-skill
openspec list --specs
```

If a new OpenSpec change is active, validate that change by name:

```bash
openspec validate <change-name>
openspec status --change <change-name>
```

## Notes

The root `README.md` is project documentation. It is intentionally outside the `skill-smith/` skill package so it does not become part of the skill's runtime context.
