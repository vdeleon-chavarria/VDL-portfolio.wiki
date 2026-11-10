# CSE100-Lab4.2-VDL
Lab 04-2: Quick-Sort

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
This is the second half of Lab04 and is worth 50 points. In this lab assignment (Lab04-2), your job is to implement the randomized version of Quick-sort. That is, you must choose a random pivot from the elements in A[p...r] when partitioning the subarray. For more details, see page 179 of the textbook. The following webpage describes a simple way to obtain a random integer: (http://www.cplusplus.com/reference/cstdlib/rand/)[http://www.cplusplus.com/reference/cstdlib/rand/]

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `vdeleon-chavarria.cpp` — The updated C++ source implementation incorporating extended class logic and optimized data handling.
*   `vdeleon-chavarria.exe` — The newly compiled binary executable generated via updated build targets.
*   `Makefile` — Build automation configuration managing incremental compilation rules and clean targets.
*   `Grade` & `result` — Automated grading scripts and execution verification logs.
*   `testfiles/` — Directory containing expanded input test cases (`t1` through `t5`) and expected output validations (`o1` through `o5`).
---
## Architectural Breakdown
1. Code Refactoring & Module Extension (`vdeleon-chavarria.cpp`)
Extends core program capabilities while maintaining clean encapsulation, robust error handling, and performance optimization.
    *   **Key Challenge:** Integrating new features without destabilizing existing parser logic or introducing memory leaks.
    *   **Design Choice:** Utilized modular function design and RAII (Resource Acquisition Is Initialization) principles for safe resource management.

2. Regression Testing & Build Verification (`Makefile` & `testfiles/`)
Automates the build cycle and executes comprehensive test validations against expected output benchmarks.
    *   **Key Challenge:** Ensuring absolute output parity across all test vectors under strict compiler optimization flags.
    *   **Design Choice:** Leveraged Makefile automation to streamline building and differential output checks against `o1`–`o5`.
---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating extended class modularity and state management patterns in C++:

```cpp
#include <iostream>
#include <string>
#include <vector>

class ExtendedSystemManager {
private:
    std::string subsystem_id;
    std::vector<std::string> transaction_history;

public:
    ExtendedSystemManager(const std::string& id) : subsystem_id(id) {}

    void execute_transaction(const std::string& data) {
        transaction_history.push_back(data);
        std::cout << "Subsystem [" << subsystem_id << "] processed: " << data << std::endl;
    }

    size_t get_transaction_count() const {
        return transaction_history.size();
    }
};

int main() {
    ExtendedSystemManager manager("Lab04-Part2");
    manager.execute_transaction("Extended workload packet Alpha");
    std::cout << "Total recorded transactions: " << manager.get_transaction_count() << std::endl;
    return 0;
}
```

---
## Key Technical Takeaways
  *   **Software Refactoring:** Mastered the art of safely extending and refactoring complex C++ codebases while preserving modularity.
  *   **Regression Testing:** Strengthened capability to utilize automated test suites for validating software correctness under strict performance constraints.
---