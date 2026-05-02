---
name: robotics-operations
description: "Robotics operations guidance for Codex when bringing up robots, configuring systemd services, layered launch files, boot sequencing, watchdogs, udev rules, robot logs, Docker ROS2 development, docker-compose, GPU containers, X11 or Wayland forwarding, USB passthrough, DDS in containers, robot web dashboards, rosbridge, FastAPI, WebSocket, WebRTC, and long-running production deployment. Trigger phrases include robot bringup, ROS2 on boot, systemd ROS2, udev robot, Docker ROS2, devcontainer ROS2, DDS container networking, robot dashboard, rosbridge, FastAPI with ROS2, and web robot interface. Do not use for pure algorithm design or architecture-only discussions without deployment/runtime concerns."
---

# Robotics Operations

Use this skill when the user task matches the description. Start with the workflow below, then open only the reference files needed for the concrete task. The upstream source repositories remain as submodules; this converted skill is the Codex-facing entrypoint.

## Workflow

1. Start with runtime topology: single robot, multi-machine, containerized, simulation, hardware, network, and operator access.
2. Make startup deterministic with layered launch, explicit health checks, stable device names, service restart policy, and log handling.
3. For containers, validate DDS discovery, shared memory, GPU/device passthrough, GUI needs, and dev-vs-deploy image boundaries.
4. For web interfaces, separate telemetry/control paths, rate-limit sensor streams, and account for authentication and network exposure.

## References

- [robot-bringup-reference.md](references/robot-bringup-reference.md)
- [docker-ros2-development-reference.md](references/docker-ros2-development-reference.md)
- [ros2-web-integration-reference.md](references/ros2-web-integration-reference.md)

## Related Skills

`$ros2-development`, `$robotics-security`, `$robotics-testing`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
