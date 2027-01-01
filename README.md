# Mueen-Autonomous-Assistive-Robot-ROSMASTER-M1
ROS 2-based autonomous assistive robot for Hajj and Umrah, featuring mecanum drive kinematics, sensor fusion, autonomous navigation, ritual tracking, and real-time web monitoring.

## Human Mobility Support Using ROSMASTER M1

### 📌 Overview
Mu'een (معين) is an autonomous assistive robot developed as an Electrical and Computer Engineering capstone project at Effat University.
The project aims to support elderly pilgrims and individuals with mobility limitations during Hajj and Umrah.

Built on the ROSMASTER M1 platform using Raspberry Pi 5 and ROS 2 Humble, the prototype integrates autonomous navigation, mecanum wheel control, sensor fusion, LiDAR-based obstacle detection, ritual tracking, and real-time web monitoring.

The system was experimentally validated in a scaled arena representing Tawaf and Sa'i.

### 🎯 Problem Statement

Performing Hajj and Umrah involves long walking distances, repetitive movements, and physically demanding rituals.

These challenges can limit the independence of elderly pilgrims and individuals with mobility impairments.

The project addresses the need for an autonomous assistive mobility system capable of following structured ritual paths, detecting obstacles, and tracking ritual progress with minimal human intervention.

### 💡 Motivation

The motivation behind Mu'een is to improve accessibility and independence for pilgrims through robotics and intelligent autonomous navigation.

The project combines electrical engineering, robotics, control systems, and embedded computing to address a real-world mobility challenge while supporting the accessibility goals of Saudi Vision 2030.

### 🎯 Objectives

- Develop an autonomous assistive robot using ROS 2 and the ROSMASTER M1 platform.
- Implement forward and inverse mecanum wheel kinematics for omnidirectional movement.
- Integrate wheel encoder and IMU measurements using an Extended Kalman Filter (EKF).
- Implement Dijkstra-based global path planning and configure MPPI for local motion control.
- Enable LiDAR-based obstacle detection and safety monitoring.
- Automate seven Tawaf rounds and seven Sa'i laps using a Finite State Machine (FSM).
- Develop a web dashboard for real-time monitoring and mission control.
- Evaluate the system through physical experiments in a scaled environment.

### 🏗️ System Architecture

The system follows a modular architecture that integrates sensing,
localization, path planning, mission management, and motion control
within the ROS 2 Humble framework.

```mermaid
flowchart TD
    A[Wheel Encoders] --> D[EKF Sensor Fusion]
    B[IMU] --> D
    C[2D LiDAR] --> E[Kaaba Detection and Localization]
    C --> F[Obstacle Detection and Costmaps]

    D --> G[Robot Pose Estimation]
    E --> G

    G --> H[Mission Manager - FSM]
    H --> I[NavFn Global Planner - Dijkstra]
    I --> J[MPPI Local Controller]
    F --> I
    F --> J

    H --> K[Tawaf, Sai and Exit Controllers]
    G --> K

    J --> L[Safety Layer]
    K --> L
    F --> L

    L --> M[Inverse Mecanum Kinematics]
    M --> N[Motor Controller]
    N --> O[Four Mecanum Wheels]

    G --> P[Web Dashboard]
    H --> P
    P --> H
```

The Raspberry Pi 5 manages high-level navigation and decision-making,
while the motor control board executes the wheel velocity commands.
All motion commands pass through a safety layer before execution.

### 🤖 Hardware
- ROSMASTER M1
- Raspberry Pi 5
- LiDAR
- RGB-D Camera (Available hardware, not used for final navigation)
- Encoder Motors

### 🧠 Software
- ROS2
- EKF and LiDAR-based initial localization
- NavFn / Dijkstra
- MPPI
- LiDAR-based obstacle detection
- Forward and inverse mecanum kinematics

### 🗺️ Navigation System
1. Perception
2. Localization & Mapping
3. Global Path Planning
4. Local Path Planning
5. Obstacle Detection & Avoidance
6. Decision Making & Ritual Tracking
7. Motion Execution

### 🧪 Simulation Results

### Physical experiment results

### Web monitoring and control dashboard

### 📚 References

#### Hardware and Technical Documentation

- [Yahboom ROSMASTER M1 – Official GitHub Repository](https://github.com/YahboomTechnology/ROSMASTER-M1)
- [Yahboom ROSMASTER M1 – Configuration and Operation Guide](https://www.yahboom.net/study/ROSMASTER-M1)
- [Yahboom ROS Motor Driver Board](https://www.yahboom.net/study/ROS-Driver-Board)
- - [Yahboom ROSMASTER M1 – Technical Tutorial](https://www.yahboom.net/study/ROSMASTER-M1/16903)
- YDLIDAR T-MINI PLUS Datasheet
- Raspberry Pi 5 Product Brief
- ICM-20948 IMU Datasheet

#### Software and Robotics Frameworks

- [ROS 2 Humble](https://docs.ros.org/en/humble/)
- [Navigation2 (Nav2)](https://docs.nav2.org/)
- [Mecanum Drive Controller – ROS 2 Control](https://control.ros.org/humble/doc/ros2_controllers/mecanum_drive_controller/doc/userdoc.html)
- - [Leet Robotics – Introduction to ROS 2 Course](https://www.leetrobotics.com/courses/intro-to-ros2)

#### Educational Resources

- [Modern Robotics – Northwestern University: Configuration Space Topology](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-3-1-configuration-space-topology/)
- [Leet Robotics – Introduction to ROS 2 Course](https://www.leetrobotics.com/courses/intro-to-ros2)

#### Research Papers

- E. W. Dijkstra, "A Note on Two Problems in Connexion with Graphs," 1959. [DOI](https://doi.org/10.1007/BF01386390)
- G. Williams, A. Aldrich, and E. A. Theodorou, "Model Predictive Path Integral Control: From Theory to Parallel Computation," 2017.
- T. Moore and D. Stouch, "A Generalized Extended Kalman Filter Implementation for the Robot Operating System," 2016.

### Acknowledgments
This project was developed as an Electrical and Computer Engineering
capstone project at Effat University. Special acknowledgment to Yahboom Technology for the ROSMASTER M1
platform and its technical resources, and to the ROS 2 and Nav2
communities for their robotics frameworks and documentation.
