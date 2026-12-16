# CSE180-FinalProject-VDL
Final Project: Search the warehouse

## Course Information
**School:** University of California, Merced

**Course:** CSE 180 - Introduction to Robotics

**Professor:** Stefano Carpin

**Term:** Fall 2026

**Course Description:** Covers the basic of robotics focusing on the algorithmic side, rather than technology. Introduces basic computational techniques concerning spatial modeling, planning, and sensor processing. The course has a strong hands-on component. Implementation of different techniques in simulation will complement the theoretical lectures.

**Date of Assignment:** Dec 11, 2026

**Lab Grade:** 90/100

**Comments:** -5: in the demo the final list had 3 false positives (7 entries for 4 people). -5: the table of estimates is wrong (signs of the coordinates), cy is given as 160 instead of 120, and the report is 3 pages (at most 2 were asked).

**Group Partner:** Nathan Kantorov

---
## Overview

This final project focuses on developing an autonomous warehouse search-and-rescue robot using C++, Python, ROS 2, Nav2, and YOLOv8. The objective is to understand how autonomous robots combine navigation, computer vision, depth sensing, and coordinate transformations to locate people within an unfamiliar environment.

The project uses a simulated TurtleBot4 robot to navigate a warehouse, detect people through a pretrained neural network, and estimate their positions on a map. The system integrates RGB-D camera data, object detection, TF2 coordinate transformations, and Nav2 navigation to identify and report detected individuals. Through this exercise, I gained experience with autonomous robotics, computer vision, sensor fusion, robot localization, path planning, and ROS 2 system integration.

---

## Private Repository Structure

The original private workspace consists of the following components:

*   `CSE180/src/search/src/search_node.cpp` — Main C++ implementation of the warehouse search controller, sensor fusion, person localization, and navigation coordination.
*   `CSE180/src/search/include/search/math.hpp` — Provides mathematical utilities for depth processing, 3D positioning, and detection clustering.
*   `CSE180/src/search/include/search/waypoints.hpp` — Defines warehouse navigation waypoints and robot orientation targets.
*   `CSE180/src/search/launch/warehouse_search.launch.xml` — Configures and launches the warehouse search and person detection nodes.
*   `CSE180/src/search/test/search_math_test.cpp` — Contains automated tests for coordinate projection, depth processing, and detection merging.
*   `CSE180/src/search/CMakeLists.txt` — Configures compilation, dependencies, and testing for the search package.
*   `CSE180/src/search/package.xml` — Defines ROS 2 package metadata and dependencies.
*   `CSE180/src/detector/detector/detector_node.py` — Implements YOLOv8-based person detection using RGB camera images.
*   `CSE180/src/detector/setup.py` — Configures the Python ROS 2 package and executable entry point.
*   `CSE180/src/detector/requirements.txt` — Defines Python dependencies for object detection.
*   `CSE180/src/gotogoal/` — Contains the Go-to-Goal navigation package developed in an earlier lab.
*   `CSE180/src/patrol/` — Contains the autonomous patrol package from an earlier lab.
*   `CSE180/src/scout/` — Contains the object scouting and navigation package from an earlier lab.
*   `CSE180/src/safedrive/` — Contains the robot velocity safety controller from an earlier lab.
*   `CSE180/src/build/`, `install/`, `log/` — Contain generated ROS 2 build artifacts, installation files, and diagnostic logs.

---

## Architectural Breakdown

1. ROS 2 System Integration & Node Communication (`search_node.cpp`, `warehouse_search.launch.xml`)

The system coordinates multiple ROS 2 nodes to support autonomous navigation, object detection, and person localization.
    *   **Key Challenge:** Managing communication between camera sensors, detection nodes, navigation components, and visualization tools.
    *   **Design Choice:** Used ROS 2 publishers, subscribers, launch configurations, and message interfaces to integrate the robot's primary subsystems.

2. YOLOv8 Person Detection (`detector_node.py`)

The program processes RGB camera images using a pretrained YOLOv8 neural network to identify people within the environment.
    *   **Key Challenge:** Detecting people accurately while managing computational limitations during real-time operation.
    *   **Design Choice:** Used the Ultralytics YOLOv8 model with configurable confidence thresholds, image processing, and CPU-based inference.

3. RGB-D Sensor Fusion & 3D Localization (`search_node.cpp`, `math.hpp`)

The system combines object detection results with depth measurements to estimate the three-dimensional locations of detected individuals.
    *   **Key Challenge:** Converting two-dimensional image detections into accurate spatial coordinates while handling noisy or missing depth measurements.
    *   **Design Choice:** Applied camera calibration, timestamp synchronization, depth filtering, and geometric projection to calculate 3D positions.

4. Coordinate Transformations & Detection Management (`search_node.cpp`, `math.hpp`)

The program transforms detected positions into the map coordinate frame and manages repeated observations.
    *   **Key Challenge:** Maintaining consistent person locations when the robot observes the same individual from different positions.
    *   **Design Choice:** Used TF2 coordinate transformations, observation tracking, and proximity-based clustering to organize detected locations.

5. Autonomous Warehouse Navigation (`search_node.cpp`, `waypoints.hpp`)

The robot navigates through predefined warehouse waypoints while collecting sensor information and searching for people.
    *   **Key Challenge:** Coordinating movement through warehouse corridors while maintaining continuous detection capabilities.
    *   **Design Choice:** Integrated Nav2 navigation, waypoint sequencing, configurable scan headings, and observation intervals to support systematic exploration.

6. Visualization, Reporting & Automated Testing (`search_node.cpp`, `search_math_test.cpp`)

The system visualizes detected locations and produces a final report containing estimated person positions.
    *   **Key Challenge:** Distinguishing individual detections from repeated observations while verifying localization calculations.
    *   **Design Choice:** Used RViz visualization markers, map-coordinate reporting, and automated unit tests to evaluate geometric calculations and detection merging.

---

## Clean Code Sample (Sanitized Concept)

The following simplified example demonstrates basic three-dimensional position representation in C++ without revealing the project's original navigation, object detection, or sensor fusion implementation.

```cpp
#include <iostream>

using namespace std;

// Generic 3D coordinate representation
struct Position {
    double x;
    double y;
    double z;
};

int main() {
    Position point = {1.0, 2.0, 3.0};

    cout << "Position: "
         << point.x << ", "
         << point.y << ", "
         << point.z << endl;

    return 0;
}
```

---

## Key Technical Takeaways

*   **Nav2 Framework:** Learned how to use navigation actions, localization, and path planning to guide robots through simulated environments.
*   **YOLOv8 Object Detection:** Gained experience integrating deep learning models with ROS 2 for person detection.
*   **RGB-D Sensor Fusion:** Learned how RGB images and depth measurements can be combined to estimate spatial positions.
*   **Sensor Synchronization:** Explored the importance of timestamps when combining detections, depth images, and robot transformations.
*   **Detection Clustering:** Learned how repeated observations can be grouped to avoid reporting the same individual multiple times.
*   **RViz Visualization:** Gained experience displaying detected objects and navigation information in a robotic visualization environment.

---