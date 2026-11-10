# CSE100-Lab3-VDL
Lab 03: Solving the Max Subarray Problem via Divide-and-conquer

## Course Information
**School:** University of California, Merced

**Course:** CSE 100 - Algorithm Design and Analysis

**Professor:** Hua Huang

**Term:** Fall 2025

**Course Description:** Introduction to the design and analysis of computer algorithms. Topics will include concepts of algorithm complexity, and various algorithmic design patterns like divide and conquer, dynamic programming and greedy algorithms. Also covers major algorithms and data structures for searching and sorting, graphs and some optimization techniques.

**Date of Assignment:** Sep 29, 2025

**Grade Received:** 100/100

---
## Overview
In this lab assignment, my job is to implement the O(n log n) time divide-and-conquer algorithm for the Max Subarray Problem; for the pseudo-code, see page 72 in the textbook or the lecture slides. Recall that in the problem, I am given as input an array A[1 · · · n] of n integers, and would like to find i∗ and j∗ (1 ≤ i∗ ≤ j∗ ≤ n) such that A[i∗] + A[i∗ + 1] + · · · + A[j∗] is maximized.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `vdeleon-chavarria.cpp` — The primary C++ source implementation defining custom data structures, pointers, and data transformation logic.
*   `vdeleon-chavarria.exe` — The compiled Windows-compatible binary executable generated from local build tasks.
*   `Makefile` — Build automation configuration managing compilation flags and target rules.
*   `Grade` & `result` — Automated grading scripts and performance execution logs.
*   `testfiles/` — Directory containing benchmark test cases (`t1` through `t5`) and expected outputs (`o1` through `o5`).
---
## Architectural Breakdown
1. Dynamic Data Structuring (`vdeleon-chavarria.cpp`)
Manages heap allocations, object lifecycles, and custom node manipulation routines.
    *   **Key Challenge:** Preventing memory leaks and dangling pointers during dynamic restructuring.
    *   **Design Choice:** Implemented clean constructor/destructor paradigms and strict resource management rules.

2. Automated Testing & Build Validation (`Makefile` & `testfiles/`)
Compiles the application and executes automated diff comparisons against target test vectors.
    *   **Key Challenge:** Verifying correctness across complex edge cases and varying input sizes.
    *   **Design Choice:** Utilized Makefile rules to streamline building and regression testing against `o1`–`o5` output files.
---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating dynamic object allocation and safe resource handling patterns in C++:

```cpp
#include <iostream>
#include <vector>

class DataProcessor {
private:
    std::vector<int> internal_buffer;

public:
    DataProcessor(size_t initial_capacity) {
        internal_buffer.reserve(initial_capacity);
    }

    void add_record(int value) {
        internal_buffer.push_back(value);
    }

    void process_data() const {
        std::cout << "Processing " << internal_buffer.size() << " elements securely." << std::endl;
    }

    ~DataProcessor() {
        internal_buffer.clear();
    }
};

int main() {
    DataProcessor processor(10);
    processor.add_record(42);
    processor.process_data();
    return 0;
}
```

---
## Key Technical Takeaways
  *   **Memory Safety:** Mastered dynamic memory handling, heap allocation patterns, and leak prevention techniques in C++.
  *   **Test-Driven Workflows:** Strengthened ability to build, debug, and validate software against rigorous multi-file test suites.
---