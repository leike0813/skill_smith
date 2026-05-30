# Meta-skill references

Collected on 2026-05-30 for building a personal, high-quality meta-skill that creates and improves other skills.

## Selected sources

| Local path | Source | Why it is useful |
| --- | --- | --- |
| `anthropic-skill-creator/SKILL.md` | https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md | Official eval-driven skill creation workflow: drafting, test prompts, baseline comparison, benchmark aggregation, and description optimization. |
| `anthropic-skill-creator/schemas.md` | https://github.com/anthropics/skills/blob/main/skills/skill-creator/references/schemas.md | Data schemas for eval metadata, benchmark output, assertions, and review artifacts. |
| `openai-skill-creator/SKILL.md` | https://github.com/openai/skills/blob/main/skills/.system/skill-creator/SKILL.md | Codex-oriented skill creation guide with progressive disclosure, concise skill design, `agents/openai.yaml`, and validation expectations. |
| `openai-skill-creator/openai_yaml.md` | https://github.com/openai/skills/blob/main/skills/.system/skill-creator/references/openai_yaml.md | UI-facing metadata reference for OpenAI skill cards/chips. |
| `oakoss-meta-skill-creator/SKILL.md` | https://github.com/oakoss/agent-skills/blob/main/skills/meta-skill-creator/SKILL.md | Portable Agent Skills open-standard workflow, with separated anatomy, frontmatter, validation references, and reusable validation scripts. |
| `oakoss-meta-skill-creator/references/*.md` | https://github.com/oakoss/agent-skills/tree/main/skills/meta-skill-creator/references | Focused references for frontmatter rules, skill anatomy, and validation. Useful as an example of keeping `SKILL.md` lean. |
| `oakoss-meta-skill-creator/scripts/*.py` | https://github.com/oakoss/agent-skills/tree/main/skills/meta-skill-creator/scripts | Concrete validation scripts for a meta-skill that checks generated skills. |
| `daymade-skill-creator/SKILL.md` | https://github.com/daymade/claude-code-skills/blob/main/daymade-skill/skill-creator/SKILL.md | Expanded skill-creator variant with methodology, security/sanitization, packaging, and wrapper-skill concerns. |
| `daymade-skill-creator/skill-development-methodology.md` | https://github.com/daymade/claude-code-skills/blob/main/daymade-skill/skill-creator/references/skill-development-methodology.md | Detailed methodology reference for skill development and iteration. |
| `daymade-skill-creator/sanitization_checklist.md` | https://github.com/daymade/claude-code-skills/blob/main/daymade-skill/skill-creator/references/sanitization_checklist.md | Checklist for preventing credentials, paths, and accidental sensitive data from entering a skill package. |
| `getsentry-skill-writer/SKILL.md` | https://github.com/getsentry/skills/blob/main/skills/skill-writer/SKILL.md | Production-oriented authoring workflow focused on source capture, precision passes, registration, and validation. |
| `getsentry-skill-scanner/SKILL.md` | https://github.com/getsentry/skills/blob/main/skills/skill-scanner/SKILL.md | Security scanner skill; useful for designing self-review and safety gates around generated skills. |
| `anthropic-skills-README.md` | https://github.com/anthropics/skills/blob/main/README.md | Official repository overview and examples context. |
| `openai-skills-README.md` | https://github.com/openai/skills/blob/main/README.md | OpenAI skills catalog overview. |

## Licensing notes

- `anthropic-skill-creator/LICENSE.txt` and `daymade-skill-creator/LICENSE.txt` were downloaded from their corresponding skill directories.
- `getsentry-LICENSE` was downloaded from https://github.com/getsentry/skills/blob/main/LICENSE.
- I did not find root-level `LICENSE` or `LICENSE.txt` files in `openai/skills` or `oakoss/agent-skills` during collection. Treat those sources as references unless their license is clarified upstream.

## Candidates not saved

- ComposioHQ `awesome-claude-skills/skill-creator` appeared in search results, but the raw path advertised by marketplace pages returned 404 during collection, so it was excluded.
- Marketplace mirror pages were not saved when a GitHub raw source was available, to avoid stale or reformatted copies.
