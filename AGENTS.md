# Repository Guidelines

## Project Structure & Module Organization

This repository packages ROS and robotics guidance as Codex skills. Converted skills live under `.codex/skills/<skill-name>/`. Each skill should contain a concise `SKILL.md`, optional `references/` for longer source material, and `agents/openai.yaml` for Codex metadata. Upstream sources are kept as Git submodules: `henki_ros2_best_practices/`, `ros2-claude-code-template/`, and `robotics-agent-skills/`. The root `README.md` is the user-facing overview; `.codex/skills/SOURCE_ATTRIBUTION.md` tracks source commits and attribution.

## Build, Test, and Development Commands

There is no application build step for this repository. Use these checks after edits:

```bash
git submodule status
python3 /home/starlab/.agents/skills/claude-skill-converter/scripts/validate_codex_skill.py .codex/skills/<skill-name>
rg -n '\.claude|CLAUDE\.md|TodoWrite|Task tool|allowed-tools|\$ARGUMENTS|Claude Code' .codex/skills
```

Run the validator for every changed skill directory. Run `npm test` only if JavaScript files are added or modified.

## Coding Style & Naming Conventions

Keep Markdown concise and task-oriented. Use ATX headings (`#`, `##`) and fenced code blocks for commands. Skill folder names and `name` frontmatter must match lowercase hyphen-case, for example `ros2-development`. `SKILL.md` frontmatter must contain only `name` and `description`. Prefer ASCII in generated files unless preserving quoted upstream content requires otherwise.

## Testing Guidelines

Validate structure, links, frontmatter, and Codex metadata with the skill validator. For documentation-only changes, verify referenced paths exist and examples match actual skill names. Avoid leaving Claude-specific runtime assumptions in converted skills unless they are explicitly documented as source attribution.

## Commit & Pull Request Guidelines

History currently has only `Initial commit`, so use a simple imperative commit subject such as `Add ROS2 Codex skills` or `Update README skill guide`. Pull requests should describe the changed skills or docs, list validation commands run, and mention any submodule commit updates. Include screenshots only for rendered documentation changes when formatting is important.

## Agent-Specific Instructions

Do not edit files inside submodules unless the task explicitly targets upstream source content. Treat submodules as read-only references for conversion work. Keep generated Codex skills repo-local under `.codex/skills/`; do not install or write to global skill directories.
