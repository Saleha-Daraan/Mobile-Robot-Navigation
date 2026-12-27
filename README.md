
# Mobile Robot Navigation

Autonomous mobile robot navigation and obstacle avoidance using Bug 0 and Bug 1 algorithms, implemented in ROS and simulated in Gazebo.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![ROS Noetic](https://img.shields.io/badge/ROS_Noetic-22314E?style=flat-square&logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-F58113?style=flat-square&logo=gazebo&logoColor=white)
![URDF](https://img.shields.io/badge/URDF-7454C6?style=flat-square)
![LiDAR](https://img.shields.io/badge/LiDAR-00B8A9?style=flat-square)
![Developed](https://img.shields.io/badge/Developed-2023-7454C6?style=flat-square)

## Project Objectives

- Explore sensor-based motion planning.
- Implement Bug 0 and Bug 1 navigation algorithms.
- Detect and avoid obstacles using LiDAR.
- Navigate toward predefined goal positions.
- Simulate robot behavior in ROS and Gazebo.

## Navigation Algorithms

Bug algorithms are sensor-based motion planning algorithms that enable a mobile robot to navigate from a start position to a goal position in an environment with unknown obstacles.

### Bug 0

- Moves directly toward the goal.
- Follows the obstacle boundary when an obstacle is encountered.
- Leaves the boundary when it can move toward the goal again.
- Does not require memory or distance-to-goal information.
- Does not guarantee reaching the goal even when a valid path exists.

### Bug 1

- Moves directly toward the goal until encountering an obstacle at the hit point.
- Traverses the entire obstacle boundary.
- Identifies the boundary point closest to the goal as the leave point.
- Returns to the leave point and resumes movement toward the goal.
- Requires memory to store navigation information.

### Algorithm Comparison

| Feature | Bug 0 | Bug 1 |
|---|---|---|
| Memory | Not required | Required |
| Distance to Goal | Not used | Used |
| Boundary Traversal | Partial | Full |
| Leave Point | Based on goal direction | Closest boundary point to goal |
| Path Finding | Not guaranteed | Guaranteed under theoretical assumptions |
| Shortest Path | Not guaranteed | Not guaranteed |

## Installation & Usage

### Prerequisites

- Ubuntu 20.04
- ROS Noetic
- Gazebo
- Python 3
- Catkin
- Xacro
- ROS navigation and sensor message packages

### 1. Clone the Repository

```bash
git clone https://github.com/Saleha-Daraan/Mobile-Robot-Navigation.git
cd Mobile-Robot-Navigation
```

### 2. Build the Workspace

```bash
source /opt/ros/noetic/setup.bash
chmod +x src/bug_robot_algorithms/scripts/*.py
catkin_make
source devel/setup.bash
```

### 3. Launch the Simulation

```bash
roslaunch bug_robot_description bug_world.launch
```

### 4. Run Bug 0

In a new terminal, source the workspace and launch the supporting navigation nodes:

```bash
source devel/setup.bash
roslaunch bug_robot_algorithms bug0_pre.launch
```

In another terminal:

```bash
source devel/setup.bash
rosrun bug_robot_algorithms bug0_algorithm.py
```

### 5. Run Bug 1

Stop the Bug 0 algorithm and its supporting nodes before running Bug 1.

```bash
source devel/setup.bash
roslaunch bug_robot_algorithms bug1_pre.launch
```

In another terminal:

```bash
source devel/setup.bash
rosrun bug_robot_algorithms bug1_algorithm.py
```

### Default Navigation Parameters

| Parameter | X | Y |
|---|---:|---:|
| Initial Position | -2 | 1 |
| Goal Position | 2 | -2 |

Run all workspace commands from the repository directory.

**Note:** This project uses the legacy ROS Noetic environment. The execution instructions are based on the original source and launch files and have not been re-tested.
