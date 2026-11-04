# CSE031-Lab2-VDL
Lab 02: GDB and Pointers

## Course Information
**School:** University of California, Merced

**Course:** CSE 031 - Computer Organization and Assembly Language

**Professor:** Santosh Chandrasekhar

**Term:** Spring 2025

**Course Description:** Exposes students to the underlying structure of machines. Starting from C programming, pointers, data representation, MIPS instruction-set, Compilation process and down to Hardware implementation.

**Date of Assignment:** Feb 20, 2025

**Grade Received:** 20/20

---
## Overview
By now, I have “mastered” the skills of coding and compiling my programs in a terminal. The next step is to further explore the tools I can use in the terminal to enhance my “programming experience”. The goal of this lab is to learn how to use GDB to debug and fix errors in my programs. I practiced the use of pointers and how they are related to memory. I referred to chapter 5 of K&R for references on pointers.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `appendTest.c` — A utility module testing array data appending and bounds management.
*   `arrCopy.c` — An implementation demonstrating dynamic array duplication and pointer-based traversal.
*   `average.c` & `average_original.c` — Statistical calculation programs utilizing array pointers.
*   `pointers.c` — A core script demonstrating pointer arithmetic, memory addresses, and dereferencing concepts.
*   `punishment.c` — A control-flow module handling input validation and formatted output sequences.
*   `assignAnswers.txt` — Written answers and solution notes for lab assignments.
*   `tpsAnswers.txt` — Technical analysis regarding GDB debugging workflows and memory constraints.

---
## Architectural Breakdown
1. Pointer Arithmetic & Memory Addressing (`pointers.c`)
Demonstrates low-level memory interactions and direct pointer referencing.
    * **Key Challenge:** Managing memory addresses safely without introducing undefined behavior or segmentation faults.
    * **Design Choice:** Utilized explicit pointer declarations and address-of operators (`&`) to inspect and trace variable storage locations in memory.

2. Dynamic Array Copying (`arrCopy.c`)
Handles safe array duplication using pointer offset navigation.
    * **Key Challenge:** Ensuring deep copies of arrays without leaving dangling pointers or memory corruption.
    * **Design Choice:** Implemented pointer-based traversal loops to copy elements iteratively between source and destination arrays.

3. Dataset Statistics Calculation (`average.c`)
Computes dataset averages iteratively utilizing array pointers and modular functions.
    * **Key Challenge:** Correctly traversing array bounds using pointer arithmetic rather than standard index notation.

---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating pointer-based array traversal and copying techniques used in `arrCopy.c`:

```c
#include <stdio.h>
#include <stdlib.h>

/**
 * Copies elements from a source array to a destination array using pointer arithmetic.
 */
void safe_array_copy(const int *source, int *destination, int size) {
    if (source == NULL || destination == NULL || size <= 0) {
        return;
    }
    
    const int *src_ptr = source;
    int *dest_ptr = destination;
    
    for (int i = 0; i < size; i++) {
        *dest_ptr = *src_ptr;
        src_ptr++;
        dest_ptr++;
    }
}

int main() {
    int original[] = {10, 20, 30, 40, 50};
    int size = sizeof(original) / sizeof(original[0]);
    int *copy = (int *)malloc(size * sizeof(int));
    
    if (copy != NULL) {
        safe_array_copy(original, copy, size);
        printf("Successfully copied array elements using pointer arithmetic.\n");
        free(copy);
    }
    
    return 0;
}
```

---
## Key Technical Takeaways
  * **Debugging with GDB:** Utilized breakpoints, step execution, and backtraces to isolate and resolve segmentation faults and logic bugs in pointer-heavy C code.
  * **Memory & Pointers:** Mastered pointer arithmetic, address referencing, and safe array manipulation in compliance with systems programming best practices.
---