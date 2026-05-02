---
name: robotics-software-architecture
description: "Robotics software architecture guidance for Codex when designing robot modules, behavior trees, finite state machines, hardware abstraction layers, perception-planning-control boundaries, safety systems, watchdogs, graceful degradation, real-time tradeoffs, APIs, and reusable robotics libraries. Trigger phrases include robot architecture, robotics design patterns, behavior tree, FSM, HAL, safety monitor, watchdog, real-time robot software, sim-to-real, fleet architecture, SOLID for robots, and robotics API design. Do not use for narrow ROS2 build errors or low-level package syntax questions."
---

# Robotics Software Architecture

Use this skill when the user task matches the description. Start with the workflow below, then open only the reference files needed for the concrete task. The upstream source repositories remain as submodules; this converted skill is the Codex-facing entrypoint.

## Workflow

1. Start from the robot risk profile: physical consequences, timing deadlines, sensor uncertainty, and hardware diversity.
2. Choose an architecture pattern deliberately: behavior tree, FSM, pipeline, HAL, watchdog, graceful degradation, or fleet pattern.
3. Keep safety and real-time boundaries explicit; do not mix hard real-time control with best-effort orchestration paths.
4. When ROS2-specific implementation is needed, pair this with the ROS2 development or clean architecture skill.

## References

- [robotics-design-patterns.md](references/robotics-design-patterns.md)
- [robotics-software-principles.md](references/robotics-software-principles.md)

## Related Skills

`$ros2-development`, `$ros2-clean-architecture`, `$robotics-testing`, `$robotics-security`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
