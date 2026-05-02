---
name: docker-ros2-development
description: "Use for ROS2 container tasks involving Dockerfiles, docker-compose, devcontainers, multi-stage builds, DDS discovery, shared memory, GPU access, X11 or Wayland forwarding, USB devices, CI images, and dev-vs-deploy workflows. Trigger on Docker with ROS2. Do not use for bare-metal bringup or web bridge design."
---

# Docker ROS2 Development

Use this skill when the user task matches the description. Open only the references needed for the concrete task; they preserve upstream ROS and robotics guidance while this file defines the Codex-facing playbook.

## When to Use

- Containerizing a ROS2 workspace or robot stack.
- Debugging DDS, GPU, GUI, USB, or volume behavior in containers.

## Inputs to Confirm

- Base image, ROS2 distribution, workspace layout, and target platform.
- DDS middleware, network mode, device access, and GUI/GPU needs.
- Whether the container is for development, CI, or deployment.

## Workflow

- Separate dev and deploy image requirements.
- Validate DDS discovery, shared memory, and network assumptions.
- Handle GPU, GUI, and USB passthrough explicitly.
- Keep build artifacts and bind mounts performant and reproducible.

## Expected Output

- Dockerfile, Compose, devcontainer, or container debugging guidance.
- Runtime commands and known platform constraints.

## Final Checks

- DDS discovery works across intended containers.
- Device/GPU/GUI access is explicit and least-privilege where possible.
- Build cache and mounted volumes do not hide source or dependencies.

## References

- [docker-ros2-development-reference.md](references/docker-ros2-development-reference.md)

## Related Skills

`$ros2-development`, `$robot-bringup`, `$robotics-security`, `$robotics-testing`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
