# CSE100-Lab10-VDL
Lab 10: Dynamic Programming - Matrix Chain Multiplication

## Course Information
**School:** University of California, Merced

**Course:** CSE 100 - Algorithm Design and Analysis

**Professor:** Hua Huang

**Term:** Fall 2025

**Course Description:** Introduction to the design and analysis of computer algorithms. Topics will include concepts of algorithm complexity, and various algorithmic design patterns like divide and conquer, dynamic programming and greedy algorithms. Also covers major algorithms and data structures for searching and sorting, graphs and some optimization techniques.

**Date of Assignment:** Dec 5, 2025

**Grade Received:** 100/100

---
## Overview
In this assignment, I implemented a dynamic programming algorithm for the matrix chain multiplication problem (chapter 15.2), where the goal is to find the most computationally efficient matrix order when multiplying an arbitrary number of matrices in a row. I assumed that the entire input will be given as integers that can be stored using the standard C++ int type and that matrix sizes will be at least 1.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `vdeleon-chavarria.cpp` — Main C++ implementation of the Matrix Chain Multiplication optimization algorithm.
*   `Makefile` — Automates the compilation process.
*   `Grade` — Bash script for automated testing.
*   `testfiles/` — Contains test inputs and expected outputs.
*   `result` — Stores testing results for comparison.
---
## Architectural Breakdown
1. Dynamic Programming Structure (`vdeleon-chavarria.cpp`)
The program uses two-dimensional tables to organize intermediate calculations and track optimal solutions.
   *   **Key Challenge:** Minimizing the number of scalar multiplications required for a sequence of matrices.
    *   **Design Choice:** Applied a bottom-up dynamic programming approach to calculate and store optimal subproblem results.

2. Matrix Chain Optimization
The program evaluates different multiplication orders to determine the most computationally efficient arrangement.
    *   **Key Challenge:** Identifying the optimal multiplication order without evaluating every possible parenthesization independently.
    *   **Design Choice:** Used iterative subproblem evaluation and stored results to avoid redundant calculations.

3. Optimal Solution Reconstruction & Testing
The program reconstructs the optimal multiplication order and displays the minimum computational cost.
    *   **Design Choice:** Applied recursive processing to represent the optimal matrix parenthesization.
    *   **Testing:** Validated calculations and output formatting using five predefined test cases.
---
## Clean Code Sample (Sanitized Concept)
The following simplified example demonstrates the general concept of storing subproblem results using a two-dimensional table without revealing the project's Matrix Chain Multiplication algorithm.

```cpp
#include <iostream>
#include <vector>

using namespace std;

int main() {
    // Basic table for storing subproblem results
    int size = 4;

    vector<vector<int>> table(
        size, vector<int>(size, 0)
    );

    // Illustrative initialization
    for (int i = 0; i < size; i++) {
        table[i][i] = 0;
    }

    cout << "Dynamic programming table initialized."
         << endl;

    return 0;
}
```

---
## Key Technical Takeaways
  *   **Dynamic Programming:** Strengthened my understanding of breaking complex optimization problems into smaller, overlapping subproblems.
  *   **Matrix Chain Multiplication:** Learned how multiplication order affects computational cost without changing the final mathematical result.
  *   **Memoization & Tabulation:** Explored storing intermediate results, with a focus on bottom-up tabulation to avoid redundant computations.
---