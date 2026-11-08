# CSE031-Lab1-VDL
Lab 01: Introduction to C

## Course Information
**School:** University of California, Merced

**Course:** CSE 031 - Computer Organization and Assembly Language

**Professor:** Santosh Chandrasekhar

**Term:** Spring 2025

**Course Description:** Exposes students to the underlying structure of machines. Starting from C programming, pointers, data representation, MIPS instruction-set, Compilation process and down to Hardware implementation.

**Date of Assignment:** Apr 3, 2025

**Grade Received:** 20/20

---
## Overview
In this lab, we will continue to familiarize ourselves with programming MIPS using MARS. We will focus on memory accesses and control flow.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `compare.s` — Implements conditional comparison operators and branching logic in MIPS assembly.
*   `fib.s` — Implements recursive or iterative sequence generation algorithms in MIPS.
*   `sumAll.s` — Performs cumulative summation routines across array datasets or integer ranges.
*   `tpsAnswers.txt` — Technical analysis and conceptual write-ups regarding MIPS instruction execution and register states.
---
## Architectural Breakdown
1. Conditional Branching (`compare.s`)
Evaluates relational conditions using conditional branch instructions.
    *   **Key Challenge:** Handling signed versus unsigned comparisons and managing branch destination labels.
    *   **Design Choice:** Utilized standard MIPS conditional branching instructions (`slt`, `beq`, `bne`) to control execution flow based on register values.

2. Recursive Subroutines (`fib.s`)
Executes recursive function calls by managing return addresses and stack frames.
    *   **Key Challenge:** Preserving caller-saved and callee-saved registers across nested subroutine calls.
    *   **Design Choice:** Implemented stack pointer (`$sp`) adjustments and register saving protocols (`sw`, `lw`) to maintain execution context.

3. Accumulation Processing (`sumAll.s`)
Iterates through number sets to compute cumulative sums in assembly.
    *   **Key Challenge:** Tracking loop counters while accumulating totals without overflowing registers.
---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating the style and structural patterns used in `averages.c` to securely compute datasets without data corruption:

```s
# MIPS Assembly snippet demonstrating conditional comparison and branching
.data
    msg_greater: .asciiz "Value is greater or equal\n"
    msg_less:    .asciiz "Value is smaller\n"

.text
.globl main
main:
    li $t0, 10         # Load first test value
    li $t1, 20         # Load second test value
    
    slt $t2, $t0, $t1  # Sets $t2 to 1 if $t0 < $t1, else 0
    bnez $t2, handle_less
    
    # Fallthrough for greater or equal
    j end_program

handle_less:
    # Handle less than condition
    nop

end_program:
    li $v0, 10         # Exit program syscall
    syscall
```

---
## Key Technical Takeaways
  *   **Stack Management:** Gained practical experience pushing and popping registers from the stack frame during subroutine calls.
  *   **Control Flow Logic:** Mastered conditional evaluation and branch structuring in low-level assembly environments.
---