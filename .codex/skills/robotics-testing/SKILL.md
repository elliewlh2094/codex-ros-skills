---
name: robotics-testing
description: "Robotics testing guidance for Codex when writing or reviewing unit tests, ROS node integration tests, launch_testing tests, simulation tests, hardware-in-the-loop checks, mock hardware, deterministic replay, CI pipelines, flaky ROS tests, perception tests, planning tests, and controller tests. Trigger phrases include test ROS node, launch_testing, pytest with ROS, GTest robotics, mock hardware, simulation testing, CI for robotics, flaky ROS test, trajectory golden file, and deterministic replay. Do not use for non-robotics tests unless the problem involves robot-specific timing, hardware, simulation, or middleware behavior."
---

# Robotics Testing

Use this skill when the user task matches the description. Start with the workflow below, then open only the reference files needed for the concrete task. The upstream source repositories remain as submodules; this converted skill is the Codex-facing entrypoint.

## Workflow

1. Classify the target behavior into pure domain, node integration, launch/system, simulation, hardware-in-the-loop, or regression replay.
2. Prefer deterministic synchronization over arbitrary sleeps in ROS tests.
3. Mock hardware and isolate domain logic for fast tests; reserve full ROS launch tests for communication and lifecycle behavior.
4. After code changes, run the project-specific test command requested by the repo and summarize pass/fail results.

## References

- [robotics-testing-reference.md](references/robotics-testing-reference.md)
- [ros2-testing-clean-architecture.md](references/ros2-testing-clean-architecture.md)
- [ros2-testing-standards.md](references/ros2-testing-standards.md)

## Related Skills

`$ros2-development`, `$ros2-clean-architecture`, `$robotics-software-architecture`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
