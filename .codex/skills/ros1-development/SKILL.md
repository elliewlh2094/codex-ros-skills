---
name: ros1-development
description: "Use for ROS1 work involving catkin, rospy, roscpp, roslaunch, roscore, rostopic, tf, actionlib, dynamic_reconfigure, nodelets, pluginlib, messages, services, bridges, or ROS1-to-ROS2 migration. Trigger on ROS1 maintenance or migration tasks. Do not use for ROS2-only development unless comparing or migrating from ROS1."
---

# ROS1 Development

Use this skill when the user task matches the description. Open only the references needed for the concrete task; they preserve upstream ROS and robotics guidance while this file defines the Codex-facing playbook.

## When to Use

- Maintaining or extending ROS1 packages.
- Planning migration from ROS1 to ROS2 or bridge-based interoperability.

## Inputs to Confirm

- ROS1 distribution, package type, and workspace layout.
- Whether the goal is maintenance, new ROS1 code, bridge work, or migration.
- Relevant launch files, messages, services, and runtime errors.

## Workflow

- Confirm whether the task is maintenance, new ROS1 code, or migration.
- Use ROS1-native patterns for catkin, launch XML, tf/actionlib, nodelets, and dynamic reconfigure.
- For migration, identify build, launch, parameter, QoS, lifecycle, and API differences.
- Hand off to ROS2 development when the implementation becomes ROS2-only.

## Expected Output

- ROS1 implementation, debugging, or migration guidance.
- Commands and compatibility risks when applicable.

## Final Checks

- Catkin dependencies and launch assumptions are explicit.
- Migration guidance distinguishes ROS1 behavior from ROS2 behavior.
- Bridge requirements are stated when relevant.

## References

- [ros1-development-reference.md](references/ros1-development-reference.md)

## Related Skills

`$ros2-development`, `$robotics-testing`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
