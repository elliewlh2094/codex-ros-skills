# codex-ros-skills

這個儲存庫把 ROS、ROS2 與 robotics 軟體工程相關的上游資料整理成 Codex 可使用的 skills set。轉換後的 skills 放在 `.codex/skills/`，原始來源以 Git submodule 保留，方便日後追溯與更新。

## 使用方式

在 Codex 對話中，可以用 `$skill-name` 明確指定要使用的 skill，例如：

```text
$ros2-development 幫我檢查這個 ROS2 package 的 launch file 和 package.xml
$robotics-testing 幫我替這個 lifecycle node 補 integration test
$robot-bringup 幫我規劃 robot bringup 的 systemd service
$docker-ros2-development 幫我檢查 ROS2 container 的 DDS discovery 設定
$ros2-web-integration 幫我設計 robot dashboard 的 WebSocket bridge
```

Codex 也可能依照任務內容自動選用符合 description 的 skill。每個 skill 的入口是 `.codex/skills/<skill-name>/SKILL.md`；較長的範例、規則與最佳實務會放在同一個 skill 目錄下的 `references/`。

## Skills 一覽

| Skill | 適合使用的時機 | 簡要內容 |
|---|---|---|
| `$ros2-development` | 建立或除錯 ROS2 package、node、launch file、QoS、DDS、參數、message/service/action、colcon 或 ament 設定。 | ROS2 開發通用最佳實務，包含 package 結構、build 設定、launch、QoS、lifecycle、DDS、custom interface 與常用除錯命令。 |
| `$ros2-clean-architecture` | 想用 Clean Architecture 建立 ROS2 node、adapter、lifecycle node、TF2、diagnostics 或 rosbag 工具。 | 強調 domain/application/infrastructure 分層，避免 domain layer 直接依賴 ROS2，並提供節點、通訊、service/action、TF2、diagnostics、bag 的參考模板。 |
| `$robotics-software-architecture` | 設計機器人軟體架構、behavior tree、FSM、HAL、安全監控、watchdog、real-time 邊界或 reusable robotics API。 | 聚焦 robotics 軟體架構取捨，包含感知-規劃-控制邊界、硬體抽象、故障降級、安全模式與即時性設計。 |
| `$robotics-testing` | 撰寫或檢查 ROS/robotics 的 unit test、integration test、launch_testing、simulation test、mock hardware 或 CI。 | 提供 robotics testing pyramid、ROS node integration test、硬體 mock、模擬測試、deterministic replay 與避免 flaky test 的做法。 |
| `$robotics-security` | 處理 SROS2、DDS security、網路分段、憑證、secret、robot hardening、container hardening 或 cyber-physical safety。 | 從機器人安全邊界出發，涵蓋 DDS 加密與存取控制、憑證管理、網路隔離、防火牆、最小權限與安全控制器隔離。 |
| `$robotics-perception` | 處理 camera、LiDAR、depth sensor、IMU、calibration、OpenCV、Open3D、PCL、point cloud、TF frame 或 sensor synchronization。 | 聚焦 robotics perception pipeline，包含感測器設定、校正、座標框架、點雲處理、多感測器同步、latency budget 與 recorded bag 除錯。 |
| `$robot-bringup` | 規劃 robot bringup、systemd、udev、啟動順序、health check、watchdog、log 或長時間運行的 ROS2 stack。 | 面向實機開機與服務監督，包含 layered launch、workspace sourcing、穩定裝置命名、restart policy、shutdown 與 log 管理。 |
| `$docker-ros2-development` | 處理 Dockerfile、docker-compose、devcontainer、DDS container networking、GPU/USB passthrough、X11/Wayland 或 ROS2 CI image。 | 聚焦 ROS2 container 開發與部署，包含 dev/deploy image 區分、shared memory、網路模式、build cache、volume 與裝置存取。 |
| `$ros2-web-integration` | 建立 robot dashboard、REST API、FastAPI/Flask bridge、WebSocket telemetry、rosbridge、WebRTC、browser control 或 CORS/auth。 | 聚焦 web-to-ROS2 橋接，包含 telemetry/control/media path 分離、rate limiting、backpressure、auth 與 ROS executor/async web framework 協作。 |
| `$ros1-development` | 維護 ROS1/catkin/rospy/roscpp/roslaunch 系統，或處理 ROS1 到 ROS2 migration/bridge。 | ROS1 開發與維護參考，包含 catkin workspace、tf、actionlib、dynamic_reconfigure、nodelet、pluginlib 與遷移到 ROS2 的差異檢查。 |

## 來源與授權

本 repo 目前保留三個上游來源作為 submodule：

- `henki_ros2_best_practices`
- `ros2-claude-code-template`
- `robotics-agent-skills`

轉換後的 Codex skills 來源、commit 與授權註記整理在 `.codex/skills/SOURCE_ATTRIBUTION.md`。若未來要更新上游內容，建議先更新 submodule，再重新檢查 `.codex/skills` 內的入口 skill 與 references 是否仍符合 Codex 使用方式。
