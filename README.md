# pairs_uav_deployment

Field-deployment support package for the PAIRS UAV stack. It bundles the
operator-side glue used to fly real drones: ready-to-run tmux flight sessions,
per-UAV name/world/communication configs, camera calibrations, RViz launches,
SSH key management, and helper scripts for health checks and rosbag handling.
It is the package you run on the ground station and onboard computers to bring a
mission up, rather than a node that does control or estimation itself.

## Contents

- Watchdog/diagnostic nodes used during flights:
  - `node_crash_checker.py` — reports crashed nodes to the UAV status display.
  - `trajectory_checker.py` — offline trajectory feasibility checking.
  - `rosbag_checker.py`, `rosbag_topic_size.py` — rosbag inspection helpers.
- Launch files: `node_crash_checker.launch`, `rviz.launch`, `relsense.launch`,
  `sensors.launch`, `hector_slam.launch`, `logitech_joystick.launch`,
  `rosbag_checker.launch`, `trajectory_checker.launch`, and more.
- tmux flight sessions: `just_flying`, `just_flying_aloam_octomap`, `robofly`,
  and a multi-UAV `synchronized` session.
- Configs: UAV name lists, communication config, world definitions, and a large
  set of camera calibrations.
- Operator utilities under `scripts/` (RViz config refactoring, nimbro runner,
  broadcast RC variable, ROS package checks) and host setup material under
  `miscellaneous/` (chrony, netplan, udev rules, ESC/motor configs) plus managed
  SSH keys under `ssh/`.

## Install (ROS 1 Noetic)

```bash
sudo apt install ros-noetic-pairs-uav-deployment
```

## Usage

Launch a diagnostic helper directly:

```bash
roslaunch pairs_uav_deployment node_crash_checker.launch
roslaunch pairs_uav_deployment rviz.launch
```

Start a tmux flight session (each session is self-contained):

```bash
cd tmux/just_flying && ./tmux.sh
```

The multi-UAV `synchronized` session is started and stopped with its own scripts:

```bash
cd tmux/synchronized && ./start.sh   # ./kill.sh to stop
```
