# CSE031-Lab1-VDL
Lab 01: Introduction to C

## Course Information
**School:** University of California, Merced

**Course:** CSE 031 - Computer Organization and Assembly Language

**Professor:** Santosh Chandrasekhar

**Term:** Spring 2025

**Course Description:** Exposes students to the underlying structure of machines. Starting from C programming, pointers, data representation, MIPS instruction-set, Compilation process and down to Hardware implementation.

**Date of Assignment:** Feb 6, 2025

**Grade Received:** 20/20

---
## Overview
This lab will help me become familiar with the C programming language and the tools available to you on Linux (and Linux-based) systems. In this exercise, I may do my work on the lab systems directly to minimize any headaches at the beginning of the semester. It was a good time during the first week for exploring my other options (e.g., setting up the coding environment on my own systems).

The goal of this lab is to refresh my programming skills and create simple programs that will display output to the console, read input from the user, use conditional and loop statements in C, and perform some simple error handling.

Note: I need to have a separate program for each of the parts of this lab. When I submit my assignment through CatCourses Canvas, make sure that ALL PARTS are included.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `averages.c` — The primary engine handling dynamic numeric analysis and statistical calculation.
*   `punishment.c` — A control-flow module demonstrating precise string formatting and looping constructs.
*   `pseudoAverages.txt` — The algorithmic pseudocode mapping out optimization workflows before writing C.
*   `tpsAnswers.txt` — Technical analysis and conceptual write-ups regarding compilation behavior and memory limits.
---
## Architectural Breakdown
1. Dynamic Arithmetic & Processing (`averages.c `)
The logical core of this module processes multi-type data arrays while preventing boundary and rounding errors. 
    *   **Key Challenge:** Preventing integer overflow during accumulation operations.
    *   **Design Choice:** Implemented explicit floating-point promotion rules (`(double)`) before executing divisions to retain precision during memory aggregation.

2. Formatted String Looping (`punishment.c`)
This subsystem handles repetitive generation rules based on user input, ensuring robust validation routines.
    *   **Design Choice:** Utilized safe buffered reading strategies to handle dynamic inputs without risking standard stack overflow vulnerabilities common to `scanf`.
---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating the style and structural patterns used in `averages.c` to securely compute datasets without data corruption:

```c
#include <stdio.h>

/**
 * Computes the data set average safely by enforcing floating-point promotion.
 */
double compute_safe_average(const int current_dataset[], int dataset_size) {
    if (dataset_size <= 0) {
        return 0.0;
    }
    
    long long total_accumulator = 0; // Using a wider type to catch potential overflow
    for (int index = 0; index < dataset_size; index++) {
        total_accumulator += current_dataset[index];
    }
    
    // Explicit type conversion ensures arithmetic precision
    return (double)total_accumulator / dataset_size;
}

int main() {
    int sample_data[] = {10, 20, 30, 40, 50};
    int data_length = sizeof(sample_data) / sizeof(sample_data[0]);
    
    double average_result = compute_safe_average(sample_data, data_length);
    printf("Computed Dataset Performance Average: %.2f\n", average_result);
    
    return 0;
}
```
---
#### Key Technical Takeaways
  *   **Compilation Flow:** Analyzed compiler behavior and optimization flags by tracing the output of `a.out` against raw code executions.
  *   **System Profiling:** Documented terminal environment variables and text formatting constraints within `tpsAnswers.txt`.
---