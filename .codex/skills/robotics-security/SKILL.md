---
name: robotics-security
description: "Robotics security guidance for Codex when securing ROS2 communications, SROS2, DDS encryption and access control, robot networks, firewalls, certificates, secrets, secure boot, container hardening, fleet segmentation, e-stop isolation, and cyber-physical safety boundaries. Trigger phrases include SROS2, DDS security, robot hardening, ROS2 encryption, ROS2 access control, robot firewall, robot certificates, keystore, network segmentation, secure robot deployment, and IEC 62443 for robotics. Do not use for general style review or non-robotics application security unless robot safety or ROS middleware is involved."
---

# Robotics Security

Use this skill when the user task matches the description. Start with the workflow below, then open only the reference files needed for the concrete task. The upstream source repositories remain as submodules; this converted skill is the Codex-facing entrypoint.

## Workflow

1. Identify trust boundaries first: onboard computer, DDS domain, operator network, cloud/fleet services, physical safety systems, and maintenance interfaces.
2. Apply defense in depth: DDS security, network segmentation, least privilege, secrets handling, update policy, logging, and fail-safe behavior.
3. Treat cyber compromise as a potential physical safety event; keep e-stop and safety controllers isolated from best-effort software paths.
4. For Docker or web-facing robot services, pair this with the operations skill for deployment details.

## References

- [robotics-security-reference.md](references/robotics-security-reference.md)

## Related Skills

`$robotics-operations`, `$ros2-development`, `$robotics-software-architecture`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
