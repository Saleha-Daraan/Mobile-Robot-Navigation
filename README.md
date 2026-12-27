# Mobile Robot Navigation

Autonomous mobile robot navigation and obstacle avoidance using Bug 0 and Bug 1 algorithms, implemented in ROS and simulated in Gazebo.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![ROS Noetic](https://img.shields.io/badge/ROS_Noetic-22314E?style=flat-square&logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-F58113?style=flat-square&logo=gazebo&logoColor=white)
![URDF](https://img.shields.io/badge/URDF-7454C6?style=flat-square)
![LiDAR](https://img.shields.io/badge/LiDAR-00B8A9?style=flat-square)
![Developed](https://img.shields.io/badge/Developed-2023-7454C6?style=flat-square)

## Project Objectives

- Explore autonomous mobile robot navigation.
- Implement Bug 0 and Bug 1 navigation algorithms.
- Detect and avoid obstacles using LiDAR.
- Navigate toward predefined goal positions.
- Simulate robot behavior in ROS and Gazebo.

## Navigation Algorithms

### Bug 0

A reactive navigation algorithm that moves the robot
toward the goal, follows obstacle boundaries when
necessary, and resumes goal-directed movement
when the path becomes clear.

### Bug 1

A navigation algorithm that follows the entire
boundary of an encountered obstacle to identify
the closest point to the goal before resuming
goal-directed movement.

### Algorithm Comparison

| Feature | Bug 0 | Bug 1 |
|---|---|---|
| Navigation Type | Reactive | Reactive |
| Obstacle Handling | Partial boundary following | Full boundary traversal |
| Departure Strategy | Clear direction toward goal | Closest boundary point to goal |
| Implementation Complexity | Lower | Higher |
| Memory Requirement | Lower | Higher |
