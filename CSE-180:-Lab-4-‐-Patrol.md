# CSE180-Lab4-VDL
Lab 4: Patrol Node

## Course Information
**School:** University of California, Merced

**Course:** CSE 180 - Introduction to Robotics

**Professor:** Stefano Carpin

**Term:** Fall 2026

**Course Description:** Covers the basic of robotics focusing on the algorithmic side, rather than technology. Introduces basic computational techniques concerning spatial modeling, planning, and sensor processing. The course has a strong hands-on component. Implementation of different techniques in simulation will complement the theoretical lectures.

**Date of Assignment:** Oct 9, 2026

**Lab Grade:** 50/50

**Comments:** Correct solution - the robot drives the square tour, pauses in front of the obstacle and resumes when it is removed.

---
## Overview

This lab focuses on developing an autonomous robot patrol controller using C++ and ROS 2 (Robot Operating System). The objective is to understand how robots navigate through multiple waypoints while detecting obstacles and adjusting movement for safe operation.

The project builds upon the previous Go-to-Goal navigation controller by introducing a Patrol node that guides the robot through a sequence of four waypoints. The program uses odometry to track the robot's position, LiDAR sensor data to detect obstacles, and feedback control to generate movement commands. Through this exercise, I gained experience with ROS 2 communication, waypoint navigation, sensor integration, coordinate transformations, obstacle detection, and autonomous robotic control.

---

## Private Repository Structure

The original private workspace consists of the following components:

*   `CSE180/src/patrol/src/patrol_node.cpp` — Main C++ implementation of the autonomous patrol controller, including waypoint navigation and obstacle detection.
*   `CSE180/src/patrol/CMakeLists.txt` — Configures compilation, dependencies, and executable installation.
*   `CSE180/src/patrol/package.xml` — Defines ROS 2 package metadata and required dependencies.
*   `CSE180/src/gotogoal/` — Contains the Go-to-Goal navigation package from the previous lab.
*   `CSE180/src/safedrive/` — Contains the SafeDrive package from an earlier lab.

---

## Architectural Breakdown

1. ROS 2 Node Initialization & Communication (`patrol_node.cpp`)

The program creates a ROS 2 node responsible for processing robot sensor information and generating movement commands.
    *   **Key Challenge:** Coordinating multiple ROS 2 communication channels for navigation and obstacle detection.
    *   **Design Choice:** Used the `rclcpp` library with publishers and subscribers to exchange velocity, odometry, and laser scan messages.

2. Waypoint Generation & Coordinate Transformations (`patrol_node.cpp`)

The program generates four navigation waypoints relative to the robot's initial position and orientation.
    *   **Key Challenge:** Converting locally defined waypoint positions into the odometry coordinate frame.
    *   **Design Choice:** Applied trigonometric calculations and coordinate transformations to establish consistent navigation targets.

3. Feedback Control & Waypoint Navigation (`patrol_node.cpp`)

The program calculates movement commands to guide the robot toward each waypoint.
    *   **Key Challenge:** Maintaining accurate navigation while adjusting the robot's speed and orientation.
    *   **Design Choice:** Used proportional feedback calculations, distance thresholds, and velocity limits to control movement between waypoints.

4. LiDAR Processing & Obstacle Detection (`patrol_node.cpp`)

The program analyzes laser scan measurements to determine whether obstacles are within a predefined safety distance.
    *   **Key Challenge:** Identifying nearby obstacles while filtering invalid sensor measurements.
    *   **Design Choice:** Used `sensor_msgs::msg::LaserScan`, distance comparisons, and conditional logic to pause movement when an obstacle is detected and resume when the path is clear.

5. Patrol State Management & Package Configuration (`patrol_node.cpp`, `CMakeLists.txt`, `package.xml`)

The program tracks navigation progress and continuously cycles through the defined waypoints.
    *   **Key Challenge:** Managing waypoint transitions while responding to changes in sensor information.
    *   **Design Choice:** Used waypoint indexing, shared state variables, and a periodic control loop to maintain patrol behavior, with CMake and `ament_cmake` managing the ROS 2 package.

---

## Clean Code Sample (Sanitized Concept)

The following simplified example demonstrates basic waypoint tracking in C++ without revealing the project's original ROS 2 patrol controller, navigation calculations, or obstacle detection logic.

```cpp
#include <iostream>
#include <vector>

using namespace std;

int main() {
    vector<int> waypoints = {1, 2, 3, 4};

    // Generic waypoint sequence
    for (int waypoint : waypoints) {
        cout << "Waypoint: " << waypoint << endl;
    }

    return 0;
}
```

---

## Key Technical Takeaways

*   **Waypoint Management:** Practiced organizing navigation targets and maintaining sequential patrol behavior.
*   **Coordinate Transformations:** Applied trigonometric calculations to convert waypoint positions between reference frames.
*   **LiDAR Sensor Integration:** Learned how laser scan measurements provide information about nearby obstacles.
*   **Obstacle Detection:** Explored distance-based safety checks for pausing and resuming robot movement.

---