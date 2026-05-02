---
name: ros2-clean-architecture
description: "Use for ROS2 systems that must separate domain, application, and infrastructure layers while implementing nodes, adapters, launch, messaging, services, actions, lifecycle, TF2, diagnostics, or rosbag utilities. Trigger on Clean Architecture or dependency-boundary requests. Do not use for quick ROS2 fixes or existing non-layered codebases unless refactoring is requested."
---

# ROS2 Clean Architecture

Use this skill when the user task matches the description. Open only the references needed for the concrete task; they preserve upstream ROS and robotics guidance while this file defines the Codex-facing playbook.

## When to Use

- Designing or refactoring ROS2 code around domain/application/infrastructure layers.
- Creating ROS2 adapters that keep domain logic free of ROS2 imports or includes.

## Inputs to Confirm

- Desired architecture boundary and current package structure.
- Target artifact: node, launch/config, message adapter, service/action, lifecycle, TF2, diagnostics, or bag utility.
- Language and test strategy.

## Workflow

- Preserve the dependency rule: domain has no ROS2 dependency.
- Choose the reference matching the artifact being built.
- Adapt templates to project names, QoS, interfaces, and existing style.
- Verify imports/includes and tests prove the domain layer remains ROS-free.

## Expected Output

- Layered design, code structure, or implementation guidance.
- Explicit checks for dependency direction and test placement.

## Final Checks

- Domain tests can run without sourcing a ROS workspace.
- Infrastructure implements domain/application interfaces instead of leaking ROS2 types inward.
- Templates are customized and no placeholders remain.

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
