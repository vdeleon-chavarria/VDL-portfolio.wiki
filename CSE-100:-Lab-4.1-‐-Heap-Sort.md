# CSE100-Lab4.1-VDL
Lab 04-1: Heap-Sort

## Course Information
**School:** University of California, Merced

**Course:** CSE 100 - Algorithm Design and Analysis

**Professor:** Hua Huang

**Term:** Fall 2025

**Course Description:** Introduction to the design and analysis of computer algorithms. Topics will include concepts of algorithm complexity, and various algorithmic design patterns like divide and conquer, dynamic programming and greedy algorithms. Also covers major algorithms and data structures for searching and sorting, graphs and some optimization techniques.

**Date of Assignment:** Oct 7, 2025

**Grade Received:** 50/50

---
## Overview
In this lab assignment (lab 04-1), your job is to implement heap-sort. This is the first half of lab 04 and is worth 50 points.
---
## Private Repository Structure
The original private workspace consists of the following components:
*   `vdeleon-chavarria.cpp` — The primary C++ source implementation managing class definitions, stream parsing, and data manipulation.
*   `vdeleon-chavarria.exe` — The compiled Windows-compatible binary executable generated from local build tasks.
*   `Makefile` — Build automation configuration managing compiler flags, object dependencies, and clean rules.
*   `Grade` & `result` — Automated grading scripts and performance execution logs.
*   `testfiles/` — Directory containing input benchmark test cases (`t1` through `t5`) and expected output validations (`o1` through `o5`).
---
## Architectural Breakdown
1. Modular Class Design (`vdeleon-chavarria.cpp`)
Organizes complex program workflows using object-oriented principles, robust exception handling, and clean encapsulation.
    *   **Key Challenge:** Maintaining strict memory safety and handling invalid input streams gracefully.
    *   **Design Choice:** Implemented explicit resource management and comprehensive input validation loops.

2. Build Automation & Test Harness (`Makefile` & `testfiles/`)
Automates compilation steps and verifies output accuracy against expected test vectors.
    *   **Key Challenge:** Ensuring reproducible builds and seamless automated regression testing across multiple test cases.
    *   **Design Choice:** Configured robust Makefile build rules and automated diff checks against `o1`–`o5`.
---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating modular class encapsulation and stream validation patterns in C++:

```cpp
#include <iostream>
#include <string>
#include <vector>

class SystemController {
private:
    std::string module_name;
    std::vector<std::string> execution_logs;

public:
    SystemController(const std::string& name) : module_name(name) {}

    void log_event(const std::string& event) {
        execution_logs.push_back(event);
    }

    void execute_diagnostic() const {
        std::cout << "Running diagnostics for module: " << module_name << std::endl;
        std::cout << "Total logged events: " << execution_logs.size() << std::endl;
    }
};

int main() {
    SystemController controller("Lab04-Part1");
    controller.log_event("Initialization successful");
    controller.execute_diagnostic();
    return 0;
}
```

---
## Key Technical Takeaways
  *   **Modular Software Engineering:** Mastered structuring multi-component C++ programs with clean separation of concerns.
  *   **Automated Testing & Build Flows:** Strengthened proficiency in using Makefiles and test harnesses to validate software correctness.
---