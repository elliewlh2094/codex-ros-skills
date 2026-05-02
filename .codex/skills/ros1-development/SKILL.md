---
name: ros1-development
description: "ROS1 development guidance for Codex when building or maintaining ROS1 packages, catkin workspaces, rospy, roscpp, roslaunch, roscore, rostopic, tf, actionlib, dynamic_reconfigure, nodelets, pluginlib, message types, services, and ROS1 to ROS2 migration or bridge work. Trigger phrases include ROS1, catkin, rospy, roscpp, roslaunch, roscore, rostopic, actionlib, nodelet, dynamic reconfigure, pluginlib, ros1 bridge, and migrate ROS1 to ROS2. Do not use for ROS2-only development unless the task explicitly compares or migrates from ROS1."
---

# ROS1 Development

Use this skill when the user task matches the description. Start with the workflow below, then open only the reference files needed for the concrete task. The upstream source repositories remain as submodules; this converted skill is the Codex-facing entrypoint.

## Workflow

1. Confirm whether the task is legacy maintenance, new ROS1 code, or ROS1 to ROS2 migration.
2. Use ROS1-native patterns for catkin, launch XML, tf/actionlib, nodelets, and dynamic reconfigure when maintaining existing systems.
3. When migrating, identify API, build-system, launch, parameter, QoS, and lifecycle differences before editing.
4. If the user switches to ROS2 implementation details, hand off to the ROS2 development skill.

## References

- [ros1-development-reference.md](references/ros1-development-reference.md)

## Related Skills

`$ros2-development`, `$robotics-testing`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
