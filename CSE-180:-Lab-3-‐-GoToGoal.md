# CSE180-Lab3-VDL
Lab 3: GoToGoal Node

## Course Information
**School:** University of California, Merced

**Course:** CSE 180 - Introduction to Robotics

**Professor:** Stefano Carpin

**Term:** Fall 2026

**Course Description:** Covers the basic of robotics focusing on the algorithmic side, rather than technology. Introduces basic computational techniques concerning spatial modeling, planning, and sensor processing. The course has a strong hands-on component. Implementation of different techniques in simulation will complement the theoretical lectures.

**Date of Assignment:** Oct 2, 2026

**Lab Grade:** 50/50

**Comments:** Correct solution - the robot turns toward the goal, drives to it and stops.

---
## Overview

This lab focuses on developing a Go-to-Goal robot navigation controller using C++ and ROS 2 (Robot Operating System). The objective is to understand how robots use odometry, coordinate transformations, and feedback control to navigate toward a target position.

The project implements a Go-to-Goal node that receives robot position and orientation information, calculates a target location, and generates velocity commands to guide the robot toward its destination. The program adjusts linear and angular movement based on the robot's distance and direction relative to the goal. Through this exercise, I gained experience with ROS 2 communication, odometry processing, coordinate transformations, quaternion orientation, and autonomous robot navigation.

---

## Private Repository Structure

The original private workspace consists of the following components:

* `CSE180/src/gotogoal/src/gotogoal_node.cpp` — Main C++ implementation of the Go-to-Goal navigation controller, including odometry processing and velocity command generation.
* `CSE180/src/gotogoal/CMakeLists.txt` — Configures compilation, dependencies, and executable installation.
* `CSE180/src/gotogoal/package.xml` — Defines ROS 2 package metadata and required dependencies.
* `CSE180/src/safedrive/` — Contains the SafeDrive package from the previous lab.
* `CSE180/src/build/` — Contains workspace build metadata.
* `CSE180/src/install/` — Contains generated ROS 2 environment setup scripts.
* `CSE180/src/log/` — Stores build logs and diagnostic information.

---

## Architectural Breakdown

1. ROS 2 Node Initialization (`gotogoal_node.cpp`)

The program creates a ROS 2 node responsible for processing robot navigation information and generating movement commands.
    * **Key Challenge:** Establishing communication between robot localization data and movement control.
    * **Design Choice:** Used the `rclcpp` library to initialize the node and manage ROS 2 publishers and subscribers.

2. Odometry Processing & Robot Orientation (`gotogoal_node.cpp`)

The program receives odometry messages containing the robot's position and orientation.
    * **Key Challenge:** Interpreting robot orientation and position information for navigation calculations.
    * **Design Choice:** Used `nav_msgs::msg::Odometry` and quaternion-to-yaw conversion to determine the robot's heading.

3. Coordinate Transformations & Goal Positioning (`gotogoal_node.cpp`)

The program determines a target position and calculates its location relative to the robot.
    * **Key Challenge:** Converting positions between the robot's local coordinate frame and the odometry frame.
    * **Design Choice:** Applied trigonometric calculations and coordinate transformations to determine the direction and distance to the goal.

4. Feedback Control & Velocity Generation (`gotogoal_node.cpp`)

The program generates linear and angular velocity commands to guide the robot toward its destination.
    * **Key Challenge:** Adjusting robot movement based on distance and orientation while maintaining controlled navigation.
    * **Design Choice:** Used proportional feedback calculations, angular alignment checks, and velocity limits to control robot movement.

5. Goal Detection & Package Configuration (`gotogoal_node.cpp`, `CMakeLists.txt`, `package.xml`)

The program monitors the robot's distance from its destination and stops movement once the goal is reached.
    * **Key Challenge:** Determining when the robot has reached its target and preventing unnecessary movement.
    * **Design Choice:** Used distance-based goal detection and zero-velocity commands, while managing ROS 2 dependencies through CMake and `ament_cmake`.

---

## Clean Code Sample (Sanitized Concept)

The following simplified example demonstrates basic distance calculation in C++ without revealing the project's original ROS 2 navigation or feedback control implementation.

```cpp
#include <iostream>
#include <cmath>

using namespace std;

int main() {
    double x = 3.0;
    double y = 4.0;

    // Generic distance calculation
    double distance = sqrt(x * x + y * y);

    cout << "Distance: " << distance << endl;

    return 0;
}
```

---

## Key Technical Takeaways

* **Odometry Processing:** Learned how robots use position and orientation data to track movement.
* **Coordinate Transformations:** Practiced converting positions between local and global reference frames.
* **Quaternion Orientation:** Gained experience interpreting robot orientation using quaternion-to-yaw conversion.
* **Goal Detection:** Learned how distance-based thresholds determine when a robot reaches its destination.* **Autonomous Navigation:** Developed a deeper understanding of how localization, coordinate transformations, and feedback control work together to guide robotic movement.

---