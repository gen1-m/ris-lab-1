<div align="center">

<img src="Figures/0.%20General/logo.png" alt="Constructor University Logo" width="180" />

# 🌊 RIS Lab 1 — UUV Simulation & Control in ROS

[![ROS Noetic](https://img.shields.io/badge/ROS-Noetic-22314E?style=for-the-badge&logo=ros&logoColor=white)](https://wiki.ros.org/noetic)
[![Gazebo 11](https://img.shields.io/badge/Simulator-Gazebo_11-FF6F00?style=for-the-badge&logo=gazebo&logoColor=white)](https://classic.gazebosim.org/)
[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![LaTeX](https://img.shields.io/badge/Report-LaTeX_PDF-008080?style=for-the-badge&logo=latex&logoColor=white)](lab.pdf)

**Course:** Robotics and Intelligent Systems (`CO-542`) — Fall 2023  
**Institution:** Constructor University, Bremen • **Lecturer:** Fazel Naghdy

[Quick Start](#-quick-start) • [Tasks & Implementation](#-tasks--implementation) • [Visual Gallery](#-visual-gallery) • [Repository Structure](#-repository-structure) • [Full Report (PDF)](lab.pdf)

</div>

## Introduction 

This repo belongs to a project I did in a group of three with my team members back in my second year of Bachelor. See more below...

---

## 🧭 Table of Contents

- [Project Overview](#-project-overview)
- [Repository Structure](#-repository-structure)
- [Tasks & Implementation](#-tasks--implementation)
  - [Task 1: ROS System Introspection](#1%EF%B8%8F⃣-task-1-ros-system-introspection)
  - [Task 2: Velocity Teleoperation & Bag Logging](#2%EF%B8%8F⃣-task-2-velocity-teleoperation--bag-logging)
  - [Task 3: Custom Wrench Teleoperation Node](#3%EF%B8%8F⃣-task-3-custom-wrench-teleoperation-node)
  - [Task 4: Custom ROV Modeling & Simulation](#4%EF%B8%8F⃣-task-4-custom-rov-modeling--simulation)
- [Visual Gallery](#-visual-gallery)
- [Quick Start](#-quick-start)
- [References](#-references)

---

## 📖 Project Overview

This repository houses the complete ROS workspace artifacts, custom Python teleoperation scripts, URDF models, recorded telemetry (`rosbag`), screenshots, and LaTeX source files for **RIS Lab 1**[cite: 1, 2, 10, 13, 14, 16]. Using the `uuv_simulator` stack in ROS Noetic and Gazebo 11, the project covers four progressive stages:
1. Introspecting the `RexROV` node graph, communication topics, and services[cite: 4].
2. Remapping velocity teleoperation commands and logging trajectories to a bag file[cite: 10, 12, 13].
3. Developing a custom keyboard controller publishing 6-DOF `Wrench` forces and torques[cite: 14].
4. Designing and spawning a custom ROV (`robot_rov`) from scratch in RViz and Gazebo[cite: 16, 18].

---

## 📂 Repository Structure

```text
├── lab.tex                                     # Main LaTeX entry point for the lab report
├── lab.pdf                                     # Compiled lab report PDF
├── Chapters/                                   # LaTeX report sections
│   ├── 0. Frontpage.tex                        # Cover page
│   ├── MyChapters.tex                          # Active lab report chapters (Tasks 1–4)
│   └── ...                                     # Template & optional section files
├── General/
│   ├── Preamble.tex                            # LaTeX package imports and setup
│   └── Settings.tex                            # Custom styling and macros
├── Figures/0. General/                         # University branding & cover graphics
└── scripts_group_1/
    ├── Task_1/
    │   ├── RvizGUI.png                         # RexROV model in RViz
    │   ├── nodes.png                           # Active nodes graph
    │   ├── nodes-topics.png                    # Nodes & topics graph
    │   ├── nodes-topics-active.png             # Active nodes & topics graph
    │   ├── commands/                           # CLI screenshots (rosnode, rostopic, rosservice)
    │   ├── nodes/                              # Individual node inspection screenshots (9 files)
    │   ├── services/                           # Individual service inspection screenshots (10 files)
    │   └── topics/                             # Individual topic inspection screenshots (21 files)
    ├── Task_2/
    │   ├── uuv_teleop.launch                   # RexROV + teleop_twist_keyboard launch file
    │   ├── 2023-12-03-16-58-15.bag             # Recorded /rexrov/cmd_vel telemetry
    │   └── *.png                               # Gazebo, RViz, rqt_graph, and rqt_bag screenshots
    ├── Task_3/
    │   ├── teleop_wrench_keyboard.py           # Custom Wrench publisher node
    │   ├── teleop_wrench_control.launch        # Launches underwater world, AUV, and wrench node
    │   ├── rexrov_wrench_control.launch        # RexROV wrench control launch file
    │   └── *.png                               # Launch file screenshots
    └── Task_4/
        └── simulation/                         # Complete ROS package for custom ROV
            ├── CMakeLists.txt
            ├── package.xml
            ├── launch/
            │   ├── test_rviz.launch            # Custom ROV RViz visualization
            │   ├── test_gazebo.launch          # Custom ROV Gazebo simulation
            │   └── test_config.rviz            # Saved RViz configuration
            ├── urdf/
            │   └── test.urdf                   # Custom ROV geometric & thruster URDF
            └── world/
                └── empty_world.world           # Custom Gazebo world file[cite: 1, 4, 5, 7, 8, 10, 11, 13, 14, 15, 16, 18]

```

---

## 🛠️ Tasks & Implementation

### 1️⃣ Task 1: ROS System Introspection

Analyzed the runtime communication architecture of `uuv_gazebo/rexrov_default.launch` using `rosnode`, `rostopic`, `rosservice`, and `rqt_graph`. All 43 terminal and graph screenshots are archived under `scripts_group_1/Task_1/`.

* **Active Nodes (`scripts_group_1/Task_1/nodes/`):** `/rexrov/velocity_control`, `/rexrov/acceleration_control`, `/rexrov/thruster_allocator`, `/rexrov/joy_uuv_velocity_teleop`, `/rexrov/robot_state_publisher`, `/rexrov/ground_truth_to_tf_rexrov`, `/rexrov/urdf_spawner`, `/rviz`, `/rosout`.


* **Key Topics (`scripts_group_1/Task_1/topics/`):**
* **Control:** `/rexrov/cmd_vel`, `/rexrov/cmd_accel`, `/rexrov/cmd_force`


* **Sensors & State:** `/rexrov/pose_gt`, `/rexrov/joint_states`, `/rexrov/dvl_sonar0`–`3`, `/rexrov/rexrov/camera/camera_image`


* **Transforms & Input:** `/tf`, `/tf_static`, `/rexrov/joy`




* **Services (`scripts_group_1/Task_1/services/`):** Logger level getters/setters, dynamic parameter reconfiguration, and TF2 frame queries.


* **CLI Commands (`scripts_group_1/Task_1/commands/`):** `rosnode list/info/kill`, `rostopic list/info/echo`, and `rosservice list/info`.



---

### 2️⃣ Task 2: Velocity Teleoperation & Bag Logging

Integrated keyboard velocity control with the Gazebo simulation and recorded motion trajectories for playback.

* **Topic Remapping (`scripts_group_1/Task_2/uuv_teleop.launch`):** Launches `empty_underwater_world.launch` alongside `rexrov_default.launch` and remaps `/cmd_vel` $\rightarrow$ `/rexrov/cmd_vel` for `teleop_twist_keyboard`.


* **Telemetry Logging (`scripts_group_1/Task_2/2023-12-03-16-58-15.bag`):** Captures `geometry_msgs/Twist` commands via `rosbag record`, plots linear/angular velocity profiles in `rqt_bag`, and replays the trajectory in Gazebo using `rosbag play`.



---

### 3️⃣ Task 3: Custom Wrench Teleoperation Node

Replaced high-level velocity commands with direct force and torque control at the thruster manager level.

* **Custom Node (`scripts_group_1/Task_3/teleop_wrench_keyboard.py`):** Emulates `teleop_twist_keyboard` by publishing `geometry_msgs/Wrench` messages directly to `/rexrov/thruster_manager/input`.


* **Launch Integration (`scripts_group_1/Task_3/teleop_wrench_control.launch`):** Spawns the underwater world and RexROV (`rexrov_wrench_control.launch`) together with the custom `/teleop_wrench_keyboard` node.



---

### 4️⃣ Task 4: Custom ROV Modeling & Simulation

Packaged as a complete catkin package in `scripts_group_1/Task_4/simulation/`, featuring a custom ROV (`robot_rov`) with thrusters positioned for pitch, roll, and yaw maneuverability.

* **Robot Description (`urdf/test.urdf`):** Built using standard geometric links and strategically positioned thrusters for underwater stability.


* **RViz Inspection (`launch/test_rviz.launch`):** Combines `xacro`, `joint_state_publisher_gui`, `robot_state_publisher`, and `launch/test_config.rviz` to verify links and joint frames.


* **Gazebo Deployment (`launch/test_gazebo.launch`):** Spawns `robot_rov` into `empty_underwater_world.launch` via `gazebo_ros/spawn_model` and connects `/teleop_wrench_keyboard` to `/robot/thruster_manager/input`.



---

## 🖼️ Visual Gallery

| RexROV Model in RViz (Task 1) | Active ROS Node & Topic Graph (Task 1) |
| --- | --- |
|  |  |
| **RexROV Spawned in Gazebo (Task 2)** | **RexROV Moving in Gazebo (Task 2)** |
|  |  |
| **Recorded `Twist` Trajectory Plot (Task 2)** | **Node Graph During Bag Playback (Task 2)** |
|  |  |

| `rosnode` CLI | `rostopic` CLI | `rosservice` CLI |
| --- | --- | --- |
|  |  |  |
| **Task 2 Launch File** | **Task 3 Launch File** | **Task 3 Wrench Node Launch** |
|  |  |  |

---

## 🚀 Quick Start

### Prerequisites

* **Environment:** Ubuntu + ROS Noetic + Gazebo 11


* **ROS Packages:** `uuv_simulator` (`uuv_gazebo`, `uuv_gazebo_worlds`), `teleop_twist_keyboard`, `joint_state_publisher_gui`, `robot_state_publisher`, `xacro`, `rviz`, `rqt_graph`, `rqt_bag`



### Setup & Run Commands

```bash
# 0. Copy the custom simulation package into your catkin workspace and build
cp -r scripts_group_1/Task_4/simulation ~/catkin_ws/src/
cd ~/catkin_ws && catkin_make && source devel/setup.bash

# 1. Task 1: Launch default RexROV simulation & RViz
roslaunch uuv_gazebo rexrov_default.launch

# 2. Task 2: Launch RexROV with keyboard velocity teleoperation
roslaunch scripts_group_1/Task_2/uuv_teleop.launch

# 3. Task 2: Replay the recorded velocity bag file
rosbag play scripts_group_1/Task_2/2023-12-03-16-58-15.bag

# 4. Task 3: Launch RexROV with custom Wrench keyboard teleoperation
roslaunch scripts_group_1/Task_3/teleop_wrench_control.launch

# 5. Task 4: Inspect custom ROV URDF in RViz
roslaunch simulation test_rviz.launch

# 6. Task 4: Spawn custom ROV in Gazebo underwater world
roslaunch simulation test_gazebo.launch

```

---

## 📚 References

* [ROS Wiki — Tutorials](https://wiki.ros.org/ROS/Tutorials)


* [UUV Simulator for ROS Noetic (`kedus42/uuv_simulator_noetic`)](https://github.com/kedus42/uuv_simulator_noetic)
