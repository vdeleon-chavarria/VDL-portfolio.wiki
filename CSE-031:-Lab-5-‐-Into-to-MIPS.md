# CSE031-Lab5-VDL
Lab 05: Into to MIPS

## Course Information
**School:** University of California, Merced

**Course:** CSE 031 - Computer Organization and Assembly Language

**Professor:** Santosh Chandrasekhar

**Term:** Spring 2025

**Course Description:** Exposes students to the underlying structure of machines. Starting from C programming, pointers, data representation, MIPS instruction-set, Compilation process and down to Hardware implementation.

**Date of Assignment:** Mar 20, 2025

**Grade Received:** 20/20

---
## Overview
In this lab, I will get familiar with the programming environment I will use for MIPS programming.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `Fibonacci.asm` (and `fib.s`) — Implements iterative calculation of Fibonacci sequence numbers in MIPS assembly.
*   `myFirstMIPS.s` (and `myFirstExample.s`) — Introductory assembly scripts demonstrating basic register operations and system calls.
*   `MARS Tutorial.pdf` — Reference guide and documentation for navigating the MARS MIPS IDE and simulator.
*   `tpsAnswers.txt` — Technical analysis and conceptual write-ups regarding MIPS instruction execution and register states.
---
## Architectural Breakdown
1. Introductory Register Operations (`myFirstMIPS.s`)
Demonstrates basic instruction formatting, data movement, and syscall usage.
    *   **Key Challenge:** Understanding accumulator registers and system call conventions (`syscall`) in MIPS.
    *   **Design Choice:** Utilized standard register conventions (`$t0`, `$v0`, `$a0`) to load immediate values and print outputs.

2. Fibonacci Sequence Generation (`Fibonacci.asm`)
Computes mathematical sequence values iteratively at the assembly instruction level.
    *   **Key Challenge:** Managing branch delays, loop counters, and temporary register preservation.
    *   **Design Choice:** Implemented label-based branching (`beq`, `bne`) and jump instructions (`j`) to handle loop termination conditions.
---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating basic loop control and arithmetic in MIPS assembly:

```s
# MIPS Assembly snippet demonstrating basic loop logic
.data
    prompt: .asciiz "Calculating Fibonacci sequence in MIPS\n"

.text
.globl main
main:
    li $t0, 0          # Initialize fib(0) = 0
    li $t1, 1          # Initialize fib(1) = 1
    li $t2, 5          # Loop counter / target index
    
loop_start:
    blez $t2, loop_end # Exit if counter <= 0
    add $t3, $t0, $t1  # t3 = t0 + t1
    move $t0, $t1      # t0 = t1
    move $t1, $t3      # t1 = t3
    subi $t2, $t2, 1   # Decrement counter
    j loop_start

loop_end:
    li $v0, 10         # Exit program syscall
    syscall
```

---
## Key Technical Takeaways
  *   **MIPS Instruction Set Architecture:** Gained proficiency in writing, executing, and debugging assembly instructions using registers and memory operands.
  *   **Simulator Navigation:** Mastered the MARS IDE for stepping through execution, observing register states, and tracing instruction cycles.
---