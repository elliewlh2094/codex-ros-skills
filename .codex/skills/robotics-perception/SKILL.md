---
name: robotics-perception
description: "Use for robotics perception tasks involving cameras, LiDAR, depth sensors, IMUs, calibration, OpenCV, Open3D, PCL, point clouds, ICP, TF frames, sensor synchronization, latency, and vision deployment. Trigger on robot perception or sensor pipeline work. Do not use for generic image processing outside a robotics context."
---

# Robotics Perception

Use this skill when the user task matches the description. Open only the references needed for the concrete task; they preserve upstream ROS and robotics guidance while this file defines the Codex-facing playbook.

## When to Use

- Building or debugging robot sensor and perception pipelines.
- Working on calibration, TF frames, point clouds, detection, segmentation, or sensor synchronization.

## Inputs to Confirm

- Sensor type, data rate, frames, timestamps, and calibration state.
- Latency budget and deployment target.
- Available bags, logs, images, point clouds, or ground truth.

## Workflow

- Clarify sensor, frame, timing, calibration, throughput, and latency constraints.
- Keep outputs semantic, timestamped, and frame-aware.
- Use recorded bags or deterministic replay for debugging when possible.
- Use ROS2 development references for QoS, TF2, messages, and launch details.

## Expected Output

- Perception implementation or debugging guidance.
- Frame, calibration, synchronization, and replay checks.

## Final Checks

- Frame IDs and timestamps are consistent.
- Calibration assumptions are explicit.
- Pipeline latency and data loss risks are considered.

## References

- [robot-perception-reference.md](references/robot-perception-reference.md)

## Related Skills

`$ros2-development`, `$ros2-clean-architecture`, `$robotics-testing`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
