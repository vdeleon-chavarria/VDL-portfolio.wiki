# CSE031-Lab7-VDL
Lab 07: Procedures in MIPS

## Course Information
**School:** University of California, Merced

**Course:** CSE 031 - Computer Organization and Assembly Language

**Professor:** Santosh Chandrasekhar

**Term:** Spring 2025

**Course Description:** Exposes students to the underlying structure of machines. Starting from C programming, pointers, data representation, MIPS instruction-set, Compilation process and down to Hardware implementation.

**Date of Assignment:** Apr 10, 2025

**Grade Received:** 20/20

---
## Overview
In this lab, we will continue to familiarize ourselves with programming MIPS using MARS. We will focus on writing procedures in MIPS.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `proc1.c` & `proc1.s` — Implements basic single-level procedure calls and argument passing in MIPS.
*   `proc2.c` & `proc2.s` — Demonstrates nested procedure calls and stack pointer manipulation.
*   `proc3.c` & `proc3.s` — Explores complex recursive or multi-nested subroutines preserving return addresses (`$ra`).
*   `tpsAnswers.txt` — Technical analysis and conceptual write-ups regarding stack memory layouts and register saving conventions.
---
## Architectural Breakdown
1. Basic Procedure Translation (`proc1.c`/`proc1.s`)
Translates simple function calls from C into MIPS subroutines. 
    *   **Key Challenge:** Managing argument passing via registers (`$a0`–`$a3`) and return values (`$v0`–`$v1`).
    *   **Design Choice:** Utilized `jal` (jump and link) and `jr $ra` to execute and return from procedures safely.

2. Nested Subroutine Stack Frames (`proc2.c` / `proc2.s` & `proc3.c` / `proc3.s`)
Handles functions that call other functions, requiring preservation of return addresses.
    *   **Key Challenge:** Preventing the global `$ra` register from being overwritten during nested `jal` instructions.
    *   **Design Choice:** Allocated stack space by decrementing the stack pointer (`$sp`), storing `$ra` and saved registers (`$s0`–`$s7`), and restoring them prior to function return.
---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating stack frame setup and nested procedure execution in MIPS assembly:

```s
# MIPS Assembly snippet demonstrating stack frame allocation for nested procedures
.text
.globl nested_func
nested_func:
    # Prolouge: Allocate stack space and save return address & saved registers
    subu $sp, $sp, 8
    sw   $ra, 4($sp)
    sw   $s0, 0($sp)
    
    move $s0, $a0         # Save argument
    
    # Call a nested helper subroutine
    jal  helper_routine
    
    # Epilogue: Restore registers and stack pointer
    lw   $s0, 0($sp)
    lw   $ra, 4($sp)
    addu $sp, $sp, 8
    jr   $ra

helper_routine:
    li   $v0, 1
    jr   $ra
```

---
## Key Technical Takeaways
  *   **Stack Frame Management:** Gained hands-on experience allocating and deallocating stack memory using `$sp` during nested subroutine execution.
  *   **Register Conventions:** Mastered the rules for caller-saved versus callee-saved registers to ensure data integrity across function boundaries.
---