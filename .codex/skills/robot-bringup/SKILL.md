---
name: robot-bringup
description: "Use for robot bringup tasks involving boot sequencing, layered ROS2 launch, systemd services, udev rules, watchdogs, health checks, environment sourcing, log rotation, remote debugging, and long-running robot processes. Trigger on robot startup or production service setup. Do not use for Docker-specific or web-interface work."
---

# Robot Bringup

Use this skill when the user task matches the description. Open only the references needed for the concrete task; they preserve upstream ROS and robotics guidance while this file defines the Codex-facing playbook.

## When to Use

- Configuring a robot to start and supervise its ROS2 stack.
- Debugging boot-time race conditions, device naming, health checks, or logs.

## Inputs to Confirm

- Robot startup topology and launch layers.
- Systemd, environment, workspace, user, and network assumptions.
- Device names, health signals, and restart policy.

## Workflow

- Map startup dependencies and runtime ownership.
- Use stable udev names and explicit environment sourcing.
- Layer launch files around subsystems and health checks.
- Define restart, shutdown, and log behavior before shipping.

## Expected Output

- Bringup plan or service/launch configuration guidance.
- Operational checks for boot, restart, device discovery, and logs.

## Final Checks

- Services source the correct workspace.
- Devices have deterministic names.
- Startup ordering and health checks are explicit.

## References

- [robot-bringup-reference.md](references/robot-bringup-reference.md)

## Related Skills

`$ros2-development`, `$robotics-security`, `$robotics-testing`, `$docker-ros2-development`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
