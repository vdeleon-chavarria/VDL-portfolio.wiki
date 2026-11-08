# CSE031-Lab8-VDL
Lab 08: More Procedures in MIPS

## Course Information
**School:** University of California, Merced

**Course:** CSE 031 - Computer Organization and Assembly Language

**Professor:** Santosh Chandrasekhar

**Term:** Spring 2025

**Course Description:** Exposes students to the underlying structure of machines. Starting from C programming, pointers, data representation, MIPS instruction-set, Compilation process and down to Hardware implementation.

**Date of Assignment:** Apr 17, 2025

**Grade Received:** 20/20

---
## Overview
In this lab, we will continue to work with procedures (or functions) in MIPS. We will learn about how to apply register conventions to recursive functions.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `fib.s` — Implements sequence calculations using recursive or iterative methods.
*   `recursion.c` & `recursion.s` — Implements recursive algorithms (such as factorial or custom mathematical functions) translated into MIPS.
*   `recursion1.c` & 'recursion1.s` — Explores alternative recursive structures and deeper subroutine chaining.
*   `tpsAnswers.txt` — Technical analysis and conceptual write-ups regarding stack growth, activation records, and register preservation.
---
## Architectural Breakdown
1. Recursive Function Translation (`recursion.c` / `recursion.s`)
Translates high-level recursive functions into assembly with proper base and recursive cases.
    *   **Key Challenge:** Preserving return addresses (`$ra`) and parameter registers across multiple self-referential subroutine calls.
    *   **Design Choice:** Implemented rigorous stack frame allocation protocols, pushing `$ra` and local variables onto the stack before each recursive `jal`.

2. Advanced Stack Management (`recursion1.c` / `recursion1.s`)
Handles deeper recursive execution layers and multiple arguments.
    *   **Key Challenge:** Preventing stack overflow and register corruption during deep recursive unwinding.
    *   **Design Choice:** Standardized frame pointer and stack pointer offsets to ensure clean teardown upon reaching base cases.
---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating recursive stack frame setup and branch conditions in MIPS assembly:

```s
# MIPS Assembly snippet demonstrating a recursive function structure (e.g., factorial)
.text
.globl recursive_func
recursive_func:
    # Prologue: Save return address and argument
    subu $sp, $sp, 8
    sw   $ra, 4($sp)
    sw   $a0, 0($sp)
    
    # Base case check: if n <= 1 return 1
    li   $v0, 1
    ble  $a0, 1, recurse_end
    
    # Recursive step: f(n-1)
    subu $a0, $a0, 1
    jal  recursive_func
    
    # Multiply result by original argument (simplified concept)
    lw   $t0, 0($sp)
    mul  $v0, $v0, $t0

recurse_end:
    # Epilogue: Restore return address and stack pointer
    lw   $ra, 4($sp)
    addu $sp, $sp, 8
    jr   $ra
```

---
## Key Technical Takeaways
  *   **Activation Records:** Gained mastery over how stack frames are pushed and popped during recursive execution loops.
  *   **Low-Level Debugging:** Applied step-by-step register tracing in simulation environments to resolve recursive boundary errors.
---