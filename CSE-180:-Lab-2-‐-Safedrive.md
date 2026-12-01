# CSE180-Lab2-VDL
Lab 2: Safedrive Node

## Course Information
**School:** University of California, Merced

**Course:** CSE 180 - Introduction to Robotics

**Professor:** Stefano Carpin

**Term:** Fall 2026

**Course Description:** Covers the basic of robotics focusing on the algorithmic side, rather than technology. Introduces basic computational techniques concerning spatial modeling, planning, and sensor processing. The course has a strong hands-on component. Implementation of different techniques in simulation will complement the theoretical lectures.

**Date of Assignment:** Sep 25, 2026

**Lab Grade:** 20/30

**Comments:** The clamp is not as requested: your code uses v_max = 0.18 m/s, w_max = 0.60 rad/s, T = 0.70 s; with N = 1 (last digit of your ID) the assignment gives v_max = 0.12 m/s, w_max = 0.45 rad/s, T = 0.55 s.

---
## Overview
This lab focuses on developing a robot safety controller using C++ and ROS 2 (Robot Operating System). The objective is to understand how ROS 2 nodes communicate through topics, process velocity commands, and enforce safety constraints during robot movement.

The project implements a SafeDrive node that receives velocity commands, limits linear and angular speeds, and automatically stops the robot when commands are no longer received within a specified timeout. Through this exercise, I gained experience with ROS 2 communication, C++ programming, publisher-subscriber architecture, velocity control, and robot safety mechanisms.

---
## Private Repository Structure
The original private workspace consists of the following components:

*   `CSE180/src/safedrive/src/safedrive_node.cpp` — Main C++ implementation of the SafeDrive ROS 2 node, including velocity processing and safety controls.
*   `CSE180/src/safedrive/CMakeLists.txt` — Configures compilation, dependencies, and executable installation.
*   `CSE180/src/safedrive/package.xml` — Defines ROS 2 package metadata and required dependencies.
*   `CSE180/src/build/` — Contains workspace build metadata.
*   `CSE180/src/install/` — Contains generated ROS 2 environment setup scripts.
*   `CSE180/src/log/` — Stores build logs and diagnostic information.

---
## Architectural Breakdown
1. ROS 2 Node Initialization (`safedrive_node.cpp`)

The program creates a ROS 2 node responsible for managing robot velocity commands.
    *   **Key Challenge:** Establishing a functional ROS 2 node capable of communicating with other components.
    *   **Design Choice:** Used the `rclcpp` library to initialize the node and manage its execution lifecycle.

2. Publisher-Subscriber Communication (`safedrive_node.cpp`)

The program receives incoming movement commands and publishes processed velocity messages.
    *   **Key Challenge:** Maintaining consistent communication between incoming commands and robot movement control.
    *   **Design Choice:** Used ROS 2 publishers, subscribers, and `geometry_msgs::msg::Twist` messages to exchange velocity information.

3. Velocity Limiting & Safety Constraints (`safedrive_node.cpp`)

The program restricts linear and angular velocities to predefined safety limits.
    *   **Key Challenge:** Preventing incoming commands from exceeding the robot's configured movement limits.
    *   **Design Choice:** Applied numerical clamping to keep velocity values within acceptable ranges.

4. Command Timeout & Automatic Stopping (`safedrive_node.cpp`)

The program monitors incoming commands and stops movement when communication becomes inactive.
    *   **Key Challenge:** Preventing continued robot movement after velocity commands stop arriving.
    *   **Design Choice:** Used ROS 2 timestamps and elapsed-time comparisons to detect communication inactivity and publish zero-velocity commands.

5. Package Configuration & Build Management (`CMakeLists.txt`, `package.xml`)

The project uses ROS 2 package management tools to organize dependencies and compile the application.
    *   **Key Challenge:** Configuring the C++ application to work within the ROS 2 environment.
    *   **Design Choice:** Used CMake, `ament_cmake`, and package dependencies to manage compilation and executable installation.

---
## Clean Code Sample (Sanitized Concept)

The following simplified example demonstrates basic numerical limiting in C++ without revealing the project's original ROS 2 communication or robot safety implementation.

```cpp
#include <iostream>
#include <algorithm>

using namespace std;

int main() {
    double value = 12.5;

    // Generic numerical limiting
    double limited = clamp(value, 0.0, 10.0);

    cout << "Limited Value: " << limited << endl;

    return 0;
}
```

---
## Key Technical Takeaways

*   **Publisher-Subscriber Architecture:** Learned how ROS 2 components communicate through topics and messages.
*   **ROS 2 Message Types:** Practiced using `geometry_msgs::msg::Twist` to represent robot movement.
*   **ROS 2 Execution:** Used message callbacks, periodic execution, and node spinning to manage communication.
*   **CMake & Package Management:** Gained experience configuring and building ROS 2 C++ packages using `ament_cmake`.

---