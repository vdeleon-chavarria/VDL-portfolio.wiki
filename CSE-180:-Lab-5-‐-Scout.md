# CSE180-Lab5-VDL
Lab 5: Scout Node

## Course Information
**School:** University of California, Merced

**Course:** CSE 180 - Introduction to Robotics

**Professor:** Stefano Carpin

**Term:** Fall 2026

**Course Description:** Covers the basic of robotics focusing on the algorithmic side, rather than technology. Introduces basic computational techniques concerning spatial modeling, planning, and sensor processing. The course has a strong hands-on component. Implementation of different techniques in simulation will complement the theoretical lectures.

**Date of Assignment:** Oct 30, 2026

**Lab Grade:** 50/50

**Comments:** Correct solution - the robot detects the object ahead, parks in front of it and returns home.

---
## Overview

This lab focuses on developing an autonomous robot scouting controller using C++ and ROS 2 (Robot Operating System). The objective is to understand how robots use LiDAR sensor data, coordinate transformations, and feedback control to detect objects and navigate toward target locations.

The project implements a Scout node that detects the nearest object within a forward-facing scan region, approaches the object, and returns to its starting position. The program uses LiDAR measurements to identify targets, TF2 transformations to convert positions between coordinate frames, and velocity commands to control robot movement. Through this exercise, I gained experience with ROS 2 communication, sensor processing, coordinate transformations, state management, and autonomous robotic navigation.

---

## Private Repository Structure

The original private workspace consists of the following components:

*   `CSE180/src/scout/src/scout.cpp` — Main C++ implementation of the Scout controller, including object detection, navigation, and return-to-home behavior.
*   `CSE180/src/scout/CMakeLists.txt` — Configures compilation, dependencies, and executable installation.
*   `CSE180/src/scout/package.xml` — Defines ROS 2 package metadata and required dependencies.
*   `CSE180/src/patrol/` — Contains the autonomous patrol package from the previous lab.
*   `CSE180/src/gotogoal/` — Contains the Go-to-Goal navigation package from an earlier lab.
*   `CSE180/src/safedrive/` — Contains the robot safety controller package from an earlier lab.
*   `CSE180/.vscode/settings.json` — Contains workspace configuration for Visual Studio Code.

---

## Architectural Breakdown

1. ROS 2 Node Initialization & Communication (`scout.cpp`)

The program creates a ROS 2 node responsible for receiving sensor information and generating robot movement commands.
    *   **Key Challenge:** Coordinating sensor data, coordinate transformations, and movement control within a single node.
    *   **Design Choice:** Used the `rclcpp` library with publishers, subscribers, and a periodic timer to manage robot operations.

2. LiDAR Processing & Object Detection (`scout.cpp`)

The program analyzes laser scan measurements to identify the nearest valid object within a forward-facing region.
    *   **Key Challenge:** Filtering invalid sensor measurements and selecting a target based on distance and direction.
    *   **Design Choice:** Used `sensor_msgs::msg::LaserScan`, range validation, and geometric calculations to identify potential targets.

3. Coordinate Transformations & Target Positioning (`scout.cpp`)

The program converts detected object positions between sensor, robot, and odometry coordinate frames.
    *   **Key Challenge:** Maintaining accurate target coordinates across different reference frames.
    *   **Design Choice:** Used TF2 transformation utilities and point-stamped messages to calculate target and starting positions.

4. Feedback Control & Autonomous Navigation (`scout.cpp`)

The program generates velocity commands to guide the robot toward the detected object and back to its starting position.
    *   **Key Challenge:** Adjusting robot speed and orientation while approaching different target locations.
    *   **Design Choice:** Applied proportional feedback calculations, angular alignment checks, and velocity limits to control robot movement.

5. Navigation State Management & Error Handling (`scout.cpp`)

The program manages different stages of the scouting process and responds to unavailable coordinate transformations.
    *   **Key Challenge:** Maintaining correct navigation behavior while transitioning between detection, approach, and return operations.
    *   **Design Choice:** Used a finite-state machine, distance thresholds, and exception handling to manage navigation progress and safely stop movement when transformations fail.

---

## Clean Code Sample (Sanitized Concept)

The following simplified example demonstrates basic state management in C++ without revealing the project's original ROS 2 scouting controller, object detection, or navigation algorithms.

```cpp
#include <iostream>

using namespace std;

// Generic state representation
enum class State {
    SEARCH,
    MOVING,
    COMPLETE
};

int main() {
    State currentState = State::SEARCH;

    if (currentState == State::SEARCH) {
        cout << "Searching..." << endl;
    }

    return 0;
}
```

---

## Key Technical Takeaways

*   **TF2 Coordinate Transformations:** Gained experience converting positions between sensor, robot, and odometry reference frames.
*   **Feedback Control:** Applied proportional control concepts to adjust linear and angular robot movement.
*   **Finite-State Machines:** Learned how to organize robotic behavior into distinct navigation stages.

---