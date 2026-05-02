---
name: robotics-testing
description: "Use for robotics tests involving ROS nodes, launch_testing, pytest, GTest, simulation, hardware mocks, deterministic replay, CI, flaky timing, perception, planning, or controller validation. Trigger on robot test design or implementation. Do not use for generic non-robotics tests unless timing, hardware, simulation, or middleware behavior matters."
---

# Robotics Testing

Use this skill when the user task matches the description. Open only the references needed for the concrete task; they preserve upstream ROS and robotics guidance while this file defines the Codex-facing playbook.

## When to Use

- Designing or implementing tests for ROS/robotics behavior.
- Debugging flaky tests caused by timing, middleware, hardware, or simulation.

## Inputs to Confirm

- Behavior under test and desired confidence level.
- Available hardware, simulator, bags, fixtures, or mocks.
- Existing test framework and CI command.

## Workflow

- Classify the test as domain, node integration, launch/system, simulation, HIL, or replay.
- Prefer deterministic synchronization over arbitrary sleeps.
- Mock hardware for fast CI and reserve launch tests for communication/lifecycle behavior.
- Report the verification command and observed result.

## Expected Output

- Test strategy or focused test changes.
- Build/test commands and expected pass criteria.

## Final Checks

- Tests do not depend on unbounded sleeps.
- Hardware dependencies are mocked or explicitly marked.
- ROS graph and lifecycle assumptions are verified.

## References

- [robotics-testing-reference.md](references/robotics-testing-reference.md)
- [ros2-testing-clean-architecture.md](references/ros2-testing-clean-architecture.md)
- [ros2-testing-standards.md](references/ros2-testing-standards.md)

## Related Skills

`$ros2-development`, `$ros2-clean-architecture`, `$robotics-software-architecture`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
