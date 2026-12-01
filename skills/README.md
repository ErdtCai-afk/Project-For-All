# AI skills

Use one folder per reusable workflow. For example, `skills/study-planner/SKILL.md` would contain the skill’s name, description, instructions and a sample request. Identify the compatible assistant or runtime and explain how to load the skill there. Keep any scripts, references and assets it uses in the same folder.

## Guided Development

[Guided Development](guided-development/SKILL.md) helps you agree on a goal before coding and review a concrete result after each stage.

To use it in a project, copy the entire `guided-development` folder into the directory for your assistant, relative to the project root.

| Assistant | Resulting file | How to start |
| --- | --- | --- |
| Codex | `.agents/skills/guided-development/SKILL.md` | Mention `$guided-development` in your request. |
| Claude Code | `.claude/skills/guided-development/SKILL.md` | Enter `/guided-development` followed by your request. |

Example request: “Help me build a study planner for my class. Agree on the first version with me before editing, then let me try each stage.”

For another assistant that accepts Markdown instructions, provide the contents of the skill with your request.
