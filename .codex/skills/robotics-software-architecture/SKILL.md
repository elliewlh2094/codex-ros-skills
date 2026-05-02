---
name: robotics-software-architecture
description: "Use for robotics architecture decisions involving behavior trees, FSMs, hardware abstraction, perception-planning-control boundaries, safety monitors, watchdogs, graceful degradation, real-time tradeoffs, reusable APIs, sim-to-real, or fleet design. Trigger on robot software architecture questions. Do not use for narrow ROS2 syntax, build, or launch issues."
---

# Robotics Software Architecture

Use this skill when the user task matches the description. Open only the references needed for the concrete task; they preserve upstream ROS and robotics guidance while this file defines the Codex-facing playbook.

## When to Use

- Choosing high-level robotics patterns or module boundaries.
- Designing safety, real-time, HAL, behavior, or fleet-level architecture.

## Inputs to Confirm

- Robot platform and risk profile.
- Timing, safety, hardware, and deployment constraints.
- Existing architecture or proposed design.

## Workflow

- Start from physical risk, timing deadlines, sensor uncertainty, and hardware diversity.
- Select the architecture pattern deliberately: BT, FSM, pipeline, HAL, watchdog, graceful degradation, or fleet pattern.
- Separate hard real-time, safety, and best-effort orchestration paths.
- Pair with ROS2 skills only when implementation details require ROS middleware.

## Expected Output

- Architecture recommendation with tradeoffs.
- Concrete boundaries, responsibilities, and failure-mode guidance.

## Final Checks

- Safety-critical paths are explicit.
- Real-time and non-real-time responsibilities are separated.
- Hardware-specific details are behind stable interfaces.

## References

- [robotics-design-patterns.md](references/robotics-design-patterns.md)
- [robotics-software-principles.md](references/robotics-software-principles.md)

## Related Skills

`$ros2-development`, `$ros2-clean-architecture`, `$robotics-testing`, `$robotics-security`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
