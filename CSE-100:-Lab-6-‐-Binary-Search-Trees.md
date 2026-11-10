# CSE100-Lab6-VDL
Lab 06: Binary Search Trees

## Course Information
**School:** University of California, Merced

**Course:** CSE 100 - Algorithm Design and Analysis

**Professor:** Hua Huang

**Term:** Fall 2025

**Course Description:** Introduction to the design and analysis of computer algorithms. Topics will include concepts of algorithm complexity, and various algorithmic design patterns like divide and conquer, dynamic programming and greedy algorithms. Also covers major algorithms and data structures for searching and sorting, graphs and some optimization techniques.

**Date of Assignment:** Oct 27, 2025

**Grade Received:** 100/100

---
## Overview
In this lab your goal is to implement standard operations of binary search trees, including insert and delete. See section 12.3 in the textbook. There’re millions of ways of implementing delete operation, but you must follow exactly the same algorithm in the textbook. In this assignment the keys are integers. Your code will be tested for examples consisting of distinct keys.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `vdeleon-chavarria.cpp` — The primary C++ source implementation defining custom data structures, algorithms, and stream processing logic.
*   `vdeleon-chavarria.exe` — The compiled binary executable generated via automated local build targets.
*   `Makefile` — Build automation configuration managing optimization flags (-O3), dependency rules, and clean targets.   
*   `Grade` & `result` — Automated grading scripts and performance execution logs.
*   `testfiles/` — Directory containing benchmark input test cases (`t1` through `t5`) and expected output validations (`o1` through `o5`).
---
## Architectural Breakdown
1. Algorithmic Implementation (`vdeleon-chavarria.cpp`)
Implements sophisticated data transformation routines with an emphasis on memory safety, efficiency, and clean code patterns.
    *   **Key Challenge:** Managing dynamic memory allocations and handling large input scales without performance bottlenecks.
    *   **Design Choice:** Utilized standard template libraries, efficient searching algorithms, and RAII principles.

2. Automated Build & Test Validation (`Makefile` & `testfiles/`)
Automates the compilation cycle with rigorous optimization rules and verifies correctness against multi-file test benches.
    *   **Key Challenge:** Ensuring absolute output parity across all test vectors under strict compiler optimization flags.
    *   **Design Choice:** Configured Makefile targets to automate building and diff-based regression testing against o1–o5.
---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating performance-optimized data processing and resource management patterns in C++:

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

class AdvancedProcessor {
private:
    std::vector<int> dataset;

public:
    explicit AdvancedProcessor(size_t initial_size) {
        dataset.reserve(initial_size);
    }

    void ingest_data(const std::vector<int>& input_stream) {
        dataset = input_stream;
        std::sort(dataset.begin(), dataset.end());
    }

    void query_dataset(int target) const {
        bool exists = std::binary_search(dataset.begin(), dataset.end(), target);
        std::cout << "Value " << target << (exists ? " found" : " not found") << " in dataset cache." << std::endl;
    }
};

int main() {
    AdvancedProcessor processor(5);
    processor.ingest_data({15, 42, 7, 89, 23});
    processor.query_dataset(42);
    return 0;
}
```

---
## Key Technical Takeaways
  *  **Advanced C++ Proficiency:** Mastered complex algorithmic design, custom class structuring, and memory-safe paradigms.
  *   **Build Automation & Testing:** Strengthened capability to construct modular Makefiles and execute multi-file automated test suites.
---