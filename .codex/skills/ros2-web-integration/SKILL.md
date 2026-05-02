---
name: ros2-web-integration
description: "Use for ROS2 web integration involving robot dashboards, REST APIs, FastAPI, Flask, WebSocket telemetry, rosbridge, roslibjs, MJPEG, WebRTC, browser control, CORS, auth, and rate-limited sensor streams. Trigger on web-to-ROS2 bridge work. Do not use for non-web ROS2 nodes or general frontend tasks."
---

# ROS2 Web Integration

Use this skill when the user task matches the description. Open only the references needed for the concrete task; they preserve upstream ROS and robotics guidance while this file defines the Codex-facing playbook.

## When to Use

- Building web dashboards or APIs for ROS2 robots.
- Streaming telemetry, camera data, services, actions, or control paths between browser and ROS2.

## Inputs to Confirm

- Web framework, ROS2 node/executor model, and target browser clients.
- Telemetry/control topics, rates, payload sizes, and auth requirements.
- Network exposure and deployment environment.

## Workflow

- Separate telemetry, command, and media streaming paths.
- Choose rosbridge, REST, WebSocket, MJPEG, or WebRTC based on latency and payload needs.
- Coordinate ROS executor and async web framework behavior.
- Apply authentication, CORS, rate limits, and backpressure.

## Expected Output

- Bridge architecture or implementation guidance.
- API/streaming checks and operational risks.

## Final Checks

- Control endpoints are authenticated.
- Sensor streams are rate-limited or compressed.
- ROS executor and web event loop cannot starve each other.

## References

- [ros2-web-integration-reference.md](references/ros2-web-integration-reference.md)

## Related Skills

`$ros2-development`, `$robotics-security`, `$robotics-testing`

## Attribution

Adapted from upstream ROS and robotics skill sources listed in [source attribution](../SOURCE_ATTRIBUTION.md). Preserve upstream attribution when copying examples into user-facing documentation.
