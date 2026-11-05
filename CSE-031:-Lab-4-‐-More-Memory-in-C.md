# CSE031-Lab4-VDL
Lab 04: More Memory in C

## Course Information
**School:** University of California, Merced

**Course:** CSE 031 - Computer Organization and Assembly Language

**Professor:** Santosh Chandrasekhar

**Term:** Spring 2025

**Course Description:** Exposes students to the underlying structure of machines. Starting from C programming, pointers, data representation, MIPS instruction-set, Compilation process and down to Hardware implementation.

**Date of Assignment:** Mar 6, 2025

**Grade Received:** 20/20

---
## Overview
In this lab, I continued to investigate some of the interesting facts about how C interacts with memory. I continued to practice the use of pointers to access memory.

I referred to chapters 5 and 6 of K&R for references on pointers.

---
## Private Repository Structure
The original private workspace consists of the following components[cite: 3]:
*   `Array2D.c` — Implements two-dimensional array allocation and row/column traversal routines[cite: 3].
*   `MatrixMult.c` — Performs matrix multiplication using dynamically allocated multi-dimensional structures[cite: 3].
*   `MemCast.c` — Explores pointer casting techniques and data interpretation across different types[cite: 3].
*   `tpsAnswers.txt` — Technical analysis and conceptual write-ups regarding memory layouts and matrix operations[cite: 3].

---
## Architectural Breakdown
1. Two-Dimensional Array Management (`Array2D.c`)
Allocates and traverses grid-based data structures in memory[cite: 3].
    * **Key Challenge:** Handling pointer-to-pointer allocations and preventing memory leaks for row/column arrays.
    * **Design Choice:** Utilized arrays of pointers to dynamically assign contiguous blocks for individual matrix rows.

2. Matrix Multiplication Engine (`MatrixMult.c`)
Computes the dot product of two matrices using nested traversal loops[cite: 3].
    * **Key Challenge:** Enforcing dimension matching and handling index tracking efficiently during row-column multiplication.
    * **Design Choice:** Implemented triple-nested loops with explicit bounds checking to calculate inner products securely.

3. Pointer Casting (`MemCast.c`)
Interprets raw memory blocks through different data types[cite: 3].
    * **Key Challenge:** Avoiding strict aliasing violations and unexpected data truncation during casting.

---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating dynamic 2D array allocation and cleanup patterns used in `Array2D.c`[cite: 3]:

```c
#include <stdio.h>
#include <stdlib.h>

/**
 * Allocates a 2D array dynamically with specified rows and columns.
 */
int** allocate_2d_array(int rows, int cols) {
    int **array = (int **)malloc(rows * sizeof(int *));
    if (array == NULL) {
        return NULL;
    }
    
    for (int i = 0; i < rows; i++) {
        array[i] = (int *)malloc(cols * sizeof(int));
        if (array[i] == NULL) {
            // Free previously allocated memory on failure
            for (int j = 0; j < i; j++) {
                free(array[j]);
            }
            free(array);
            return NULL;
        }
    }
    return array;
}

void free_2d_array(int **array, int rows) {
    if (array == NULL) return;
    for (int i = 0; i < rows; i++) {
        free(array[i]);
    }
    free(array);
}
```

---
## Key Technical Takeaways
  *   **Multidimensional Memory Allocation:** Mastered the creation and destruction of dynamic 2D arrays using pointer-to-pointer structures.
  *   **Algorithmic Computation:** Implemented matrix multiplication logic while managing row-column indexing constraints and pointer casting safely.
---