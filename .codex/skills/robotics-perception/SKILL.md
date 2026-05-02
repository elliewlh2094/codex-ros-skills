---
name: robotics-perception
description: "Robotics perception guidance for Codex when working with cameras, LiDAR, depth sensors, IMUs, calibration, OpenCV, Open3D, PCL, RealSense, ZED, OAK-D, AprilTags, ArUco, stereo vision, RGBD, point clouds, ICP, TF frames, sensor synchronization, perception latency, and robot vision deployment. Trigger phrases include robot perception, camera calibration, point cloud, LiDAR, RGBD, OpenCV robotics, Open3D, PCL, RealSense, AprilTag, hand-eye calibration, sensor fusion, and perception pipeline. Do not use for generic image processing outside a robotics context."
---

# Robotics Perception

Use this skill when the user task matches the description. Start with the workflow below, then open only the reference files needed for the concrete task. The upstream source repositories remain as submodules; this converted skill is the Codex-facing entrypoint.

## Workflow

1. Clarify sensor type, coordinate frames, timing source, calibration state, throughput, and latency budget before changing code.
2. Keep perception outputs semantically meaningful and frame-aware; avoid leaking sensor-specific details into planning/control layers.
3. Use deterministic replay or recorded bags for debugging whenever possible.
4. For ROS2 transport, pair with ROS2 development references on QoS, TF2, messages, and launch configuration.

## References

- [robot-perception-reference.md](references/robot-perception-reference.md)
- [robot-specific-standards.md](references/robot-specific-standards.md)

## Related Skills

`$ros2-development`, `$ros2-clean-architecture`, `$robotics-testing`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
