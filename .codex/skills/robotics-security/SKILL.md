---
name: robotics-security
description: "Use for robot security work involving SROS2, DDS encryption, access control, certificates, secrets, firewalls, network segmentation, secure deployment, container hardening, e-stop isolation, or cyber-physical safety. Trigger on robot hardening or ROS2 security tasks. Do not use for general appsec unless robot safety or ROS middleware is involved."
---

# Robotics Security

Use this skill when the user task matches the description. Open only the references needed for the concrete task; they preserve upstream ROS and robotics guidance while this file defines the Codex-facing playbook.

## When to Use

- Hardening a ROS2 or robotics deployment.
- Reviewing security boundaries where cyber compromise can create physical risk.

## Inputs to Confirm

- Trust boundaries and network topology.
- DDS/security configuration and credential handling.
- Safety controller, e-stop, and operator access model.

## Workflow

- Identify onboard, DDS, operator, cloud, physical safety, and maintenance boundaries.
- Apply defense in depth: encryption, access control, segmentation, least privilege, secrets, logging, and fail-safe behavior.
- Keep safety controls isolated from best-effort software paths.
- Coordinate with deployment skills for Docker, web, and production runtime details.

## Expected Output

- Threat-focused hardening plan or security review findings.
- Concrete configuration or code changes when requested.

## Final Checks

- Secrets are not committed.
- Safety-critical controls do not depend solely on networked software.
- Access control covers topics, services, actions, and maintenance paths.

## References

- [robotics-security-reference.md](references/robotics-security-reference.md)

## Related Skills

`$robot-bringup`, `$docker-ros2-development`, `$ros2-web-integration`, `$ros2-development`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
