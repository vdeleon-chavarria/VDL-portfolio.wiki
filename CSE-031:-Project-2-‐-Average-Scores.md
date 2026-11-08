# CSE031-Project2-VDL
Project 2: Average Scores

## Course Information
**School:** University of California, Merced

**Course:** CSE 031 - Computer Organization and Assembly Language

**Professor:** Santosh Chandrasekhar

**Term:** Spring 2025

**Course Description:** Exposes students to the underlying structure of machines. Starting from C programming, pointers, data representation, MIPS instruction-set, Compilation process and down to Hardware implementation.

**Date of Assignment:** May 7, 2025

**Grade Received:** 110/100

---
## Overview
The objective of this project is to practice the MIPS coding skills I have learned in the class. I implemented 2 algorithms in this project – selection sort and recursive summation.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `avgScore.c` — The primary C implementation managing dynamic array statistics and data aggregation.
*   `avgScore.s` & `avgScore_Copy.s` — MIPS assembly translations of the scoring and averaging logic.
*   `testRuns.txt` — Execution logs and test run outputs verifying correctness across edge cases.
---
## Architectural Breakdown
1. Statistical Computation Engine (`avgScore.c`)
Processes dataset collections to compute accurate mathematical averages while avoiding overflow.
    *   **Key Challenge:** Handling precision loss during division operations on integer arrays.
    *   **Design Choice:** Enforced explicit floating-point type casting before executing division steps.

1. MIPS Assembly Translation (`avgScore.s`)
Replicates the score aggregation logic at the machine instruction level.
    *   **Key Challenge:** Managing loop counters and accumulator registers without corrupting caller states.
    *   **Design Choice:** Utilized standard register conventions and branching labels to iterate through data arrays safely.
---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating safe dataset averaging and precision casting in C:

```c
#include <stdio.h>

/**
 * Computes the average score safely with type promotion.
 */
double compute_average_score(const int scores[], int count) {
    if (count <= 0) {
        return 0.0;
    }
    
    long long total_sum = 0;
    for (int i = 0; i < count; i++) {
        total_sum += scores[i];
    }
    
    // Explicit promotion to double prevents integer truncation
    return (double)total_sum / count;
}

int main() {
    int student_scores[] = {85, 90, 78, 92, 88};
    int num_scores = sizeof(student_scores) / sizeof(student_scores[0]);
    
    double avg = compute_average_score(student_scores, num_scores);
    printf("Calculated Class Average: %.2f\n", avg);
    
    return 0;
}
```

---
## Key Technical Takeaways
  *   **C-to-Assembly Translation:** Mastered translating high-level arithmetic and looping constructs into low-level MIPS code.
  *   **Testing Rigor:** Verified functional correctness across diverse input ranges using automated test runs.
---