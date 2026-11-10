# CSE100-Lab2-VDL
Lab 02: Merge Sort

## Course Information
**School:** University of California, Merced

**Course:** CSE 100 - Algorithm Design and Analysis

**Professor:** Hua Huang

**Term:** Fall 2025

**Course Description:** Introduction to the design and analysis of computer algorithms. Topics will include concepts of algorithm complexity, and various algorithmic design patterns like divide and conquer, dynamic programming and greedy algorithms. Also covers major algorithms and data structures for searching and sorting, graphs and some optimization techniques.

**Date of Assignment:** Sep 17, 2025

**Grade Received:** 100/100

---
## Overview
In this lab assignment, my job is to implement Merge-Sort. Viewed the textbook for the algorithm and its pseudo-code. I must output the given elements (integers) in non- decreasing order.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `vdeleon-chavarria.cpp` — The primary C++ source implementation handling stream parsing, data transformation, and formatted output generation.
*   `vdeleon-chavarria.exe` — The compiled binary executable generated via local build targets.
*   `Makefile` — Build automation script defining compilation flags, rules, and clean targets.
*   `Grade` & `result` — Automation scripts and logs used for grading and test execution.
*   `testfiles/` — Directory containing input test cases (`t1` through `t5`) and expected output files (`o1` through `o5`).
---
## Architectural Breakdown
1. Stream Parsing & Processing (`vdeleon-chavarria.cpp`)
Reads structured input data from standard streams or files, executing core business logic while handling edge cases.
    *   **Key Challenge:** Managing file stream states and preventing infinite loops or malformed reads during unexpected input structures.
    *   **Design Choice:** Utilized robust `std::ifstream` state checks and line-by-line parsing strategies to ensure fault-tolerant execution.

2. Build Automation & Testing (`Makefile` & `testfiles/`)
Automates the compilation cycle and validates output correctness against predefined benchmark files.
    *   **Key Challenge:** Ensuring reproducible builds and streamlined regression testing across multiple test vectors.
    *   **Design Choice:** Configured Makefile rules (`all`, `clean`, `test`) to compile with strict compiler flags and automate diff comparisons against `o1`–`o5`.
---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating robust file stream handling and test case validation patterns in C++:

```cpp
#include <iostream>
#include <fstream>
#include <string>

/**
 * Validates and processes input stream data securely.
 */
bool process_input_stream(const std::string& filename) {
    std::ifstream infile(filename);
    if (!infile.is_open()) {
        std::cerr << "Error: Could not open file " << filename << std::endl;
        return false;
    }
    
    std::string line;
    while (std::getline(infile, line)) {
        // Process each structured line from the test file
        if (!line.empty()) {
            // Core data transformation logic
        }
    }
    
    infile.close();
    return true;
}

int main(int argc, char* argv[]) {
    if (argc < 2) {
        std::cout << "Usage: " << argv[0] << " <input_file>" << std::endl;
        return 1;
    }
    
    bool success = process_input_stream(argv[1]);
    return success ? 0 : 1;
}
```

---
## Key Technical Takeaways
  *   **Build Automation:** Mastered the creation of custom Makefiles to manage compilation flags, dependencies, and automated test execution.
  *   **File Stream Management:** Gained hands-on experience handling file streams, input validation, and benchmarking against automated test outputs.
---