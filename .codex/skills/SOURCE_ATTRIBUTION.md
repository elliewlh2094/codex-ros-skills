# Source Attribution

This repository keeps upstream source repositories as Git submodules and also provides converted Codex-facing skills under `.codex/skills`.

## Upstream Sources

| Source | Submodule path | Commit used | License notes |
|---|---|---|---|
| henki-robotics/henki_ros2_best_practices | `henki_ros2_best_practices` | `2db5b52da57670a91a99a8b2cebd309141f4fc6d` | Apache-2.0 license present in source repository. |
| arpitg1304/robotics-agent-skills | `robotics-agent-skills` | `8b3dfcb03d58520f244924139727a15085bea3e8` | Apache-2.0 license present in source repository. |
| harunkurtdev/ros2-claude-code-template | `ros2-claude-code-template` | `b071a781e7ab5e4801ebb59d4a30ee628f624c8b` | No license file was found locally in the inspected submodule. Converted content is attributed and adapted as project-local skill material. |

## Conversion Notes

- The submodules are the source of truth for upstream updates.
- Converted skills use Codex-compatible frontmatter with only `name` and `description`.
- Long-form source material is preserved in `references/` files so Codex can progressively load only the relevant details.
- Source paths that referred to Claude-specific project folders were rewritten to generic Codex skill references or AGENTS-style terminology.
- The operations material is split into `robot-bringup`, `docker-ros2-development`, and `ros2-web-integration` so each skill stays focused and composable.
- No production dependencies are required for these converted skills.
