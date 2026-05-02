---
name: ros2-clean-architecture
description: "Clean Architecture guidance for Codex when creating ROS2 nodes, launch files, messaging adapters, service/action adapters, lifecycle nodes, TF2 adapters, diagnostics, and rosbag utilities with domain logic isolated from ROS2 infrastructure. Trigger phrases include clean architecture ROS2, domain layer, infrastructure layer, dependency injection, ROS2 node creation, lifecycle architecture, TF2 adapter, diagnostics updater, and rosbag2 wrapper. Do not use for quick one-off scripts or projects that should follow existing non-layered architecture."
---

# ROS2 Clean Architecture

Use this skill when the user task matches the description. Start with the workflow below, then open only the reference files needed for the concrete task. The upstream source repositories remain as submodules; this converted skill is the Codex-facing entrypoint.

## Workflow

1. Preserve the dependency rule: domain has no ROS2 dependency, application orchestrates use cases, infrastructure implements ROS2 adapters.
2. Choose the narrow reference matching the requested artifact: node, launch/config, messaging, service/action, lifecycle, TF2, diagnostics, or bag utility.
3. Keep generated templates minimal and adapt names, packages, QoS, and interfaces to the user project instead of copying placeholders verbatim.
4. Verify architecture by checking imports/includes and tests: domain tests should run without sourcing a ROS workspace.

## References

- [clean-architecture-rules.md](references/clean-architecture-rules.md)
- [ros2-node-creation.md](references/ros2-node-creation.md)
- [ros2-launch-config.md](references/ros2-launch-config.md)
- [ros2-messaging-patterns.md](references/ros2-messaging-patterns.md)
- [ros2-service-action.md](references/ros2-service-action.md)
- [ros2-lifecycle.md](references/ros2-lifecycle.md)
- [ros2-transforms-tf2.md](references/ros2-transforms-tf2.md)
- [ros2-diagnostics.md](references/ros2-diagnostics.md)
- [ros2-bag-utility.md](references/ros2-bag-utility.md)

## Related Skills

`$ros2-development`, `$robotics-software-architecture`, `$robotics-testing`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
