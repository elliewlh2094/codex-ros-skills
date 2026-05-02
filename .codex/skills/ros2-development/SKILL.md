---
name: ros2-development
description: "Use for ROS2 package, node, launch, QoS, DDS, parameter, interface, colcon, ament, package.xml, and CMakeLists work. Trigger on ROS2 mechanics or build/debug tasks. Do not use for ROS1-only work, Clean Architecture layering, deployment operations, or robotics topics without ROS2 middleware details."
---

# ROS2 Development

Use this skill when the user task matches the description. Open only the references needed for the concrete task; they preserve upstream ROS and robotics guidance while this file defines the Codex-facing playbook.

## When to Use

- Building or debugging ROS2 packages, nodes, launch files, messages, services, actions, QoS, DDS, colcon, ament, package.xml, or CMakeLists.txt.
- Investigating ROS2 communication, build, parameter, workspace, or middleware issues.

## Inputs to Confirm

- ROS2 distribution, language, and package type.
- Target files or error output.
- Runtime context: simulation, robot hardware, container, or CI.

## Workflow

- Identify the concrete ROS2 mechanism involved before opening references.
- Apply single-responsibility nodes, semantic interfaces, YAML configs, ROS logging, and explicit dependencies.
- Use the focused reference for package layout, QoS, lifecycle, launch, actions, DDS, build files, or debugging commands.
- Hand off to a narrower related skill when the task is primarily architecture, testing, security, perception, or deployment.

## Expected Output

- Concrete code or configuration guidance scoped to the ROS2 mechanism.
- Commands to build, test, or inspect the ROS2 workspace when applicable.

## Final Checks

- Dependencies are declared at package level.
- Launch/config choices do not hardcode operator-tunable parameters unnecessarily.
- Relevant ROS2 build or test command is identified.

## References

- [ros2-development-reference.md](references/ros2-development-reference.md)
- [henki-ros2-best-practices.md](references/henki-ros2-best-practices.md)
- [ros2-general-conventions.md](references/ros2-general-conventions.md)
- [ros2-node-standards.md](references/ros2-node-standards.md)
- [ros2-communication-standards.md](references/ros2-communication-standards.md)
- [robot-specific-standards.md](references/robot-specific-standards.md)
- [ros2-command-reference.md](references/ros2-command-reference.md)

## Related Skills

`$ros2-clean-architecture`, `$robotics-testing`, `$robotics-security`, `$robotics-perception`, `$robot-bringup`, `$docker-ros2-development`, `$ros2-web-integration`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
