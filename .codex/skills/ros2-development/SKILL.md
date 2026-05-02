---
name: ros2-development
description: "ROS2 development guidance for Codex when building or debugging ROS2 packages, nodes, launch files, QoS, DDS, parameters, messages, services, actions, colcon, ament, and production-ready ROS2 middleware. Trigger phrases include ros2, rclpy, rclcpp, colcon, launch, QoS, DDS, package.xml, CMakeLists.txt, rosdep, lifecycle node, and custom messages. Do not use for ROS1-only work, web integration, security-only hardening, or pure non-robotics software tasks."
---

# ROS2 Development

Use this skill when the user task matches the description. Start with the workflow below, then open only the reference files needed for the concrete task. The upstream source repositories remain as submodules; this converted skill is the Codex-facing entrypoint.

## Workflow

1. Identify the ROS2 distribution, language, package type, and runtime target before editing code.
2. Apply engineering defaults first: single-responsibility nodes, application logic outside node glue, YAML config files, semantic interfaces, ROS logger usage, and integration tests for communication behavior.
3. Use the ROS2 development reference for package layout, QoS, lifecycle, launch, actions, DDS, build files, and debugging commands.
4. When the user is implementing a focused subsystem that has its own skill, prefer the narrower skill listed below.

## References

- [ros2-development-reference.md](references/ros2-development-reference.md)
- [henki-ros2-best-practices.md](references/henki-ros2-best-practices.md)
- [ros2-general-conventions.md](references/ros2-general-conventions.md)
- [ros2-node-standards.md](references/ros2-node-standards.md)
- [ros2-communication-standards.md](references/ros2-communication-standards.md)
- [robot-specific-standards.md](references/robot-specific-standards.md)
- [ros2-command-reference.md](references/ros2-command-reference.md)

## Related Skills

`$ros2-clean-architecture`, `$robotics-testing`, `$robotics-security`, `$robotics-operations`, `$robotics-perception`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
