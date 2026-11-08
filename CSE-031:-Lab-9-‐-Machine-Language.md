# CSE031-Lab9-VDL
Lab 09: Machine Language

## Course Information
**School:** University of California, Merced

**Course:** CSE 031 - Computer Organization and Assembly Language

**Professor:** Santosh Chandrasekhar

**Term:** Spring 2025

**Course Description:** Exposes students to the underlying structure of machines. Starting from C programming, pointers, data representation, MIPS instruction-set, Compilation process and down to Hardware implementation.

**Date of Assignment:** Apr 24, 2025

**Grade Received:** 20/20

---
## Overview
Since computer hardware can only communicate in 0’s and 1’s, our programs written in MIPS must be translated into machine code containing only 0’s and 1’s so that they can be executed. In this lab, we will practice the conversions between MIPS and machine code.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `individualAssign1.txt` — Individual assignment responses and conceptual problem analysis.
*   `proc1.s` & `proc2.s` — Advanced procedure and subroutine implementations managing register saves and stack frames.
*   `tpsAnswers.txt` — Technical analysis and conceptual write-ups regarding memory constraints and execution tracing.
---
## Architectural Breakdown
1. Advanced Procedure Subroutines (`proc1.s` & `proc2.s`)
Manages complex multi-register operations and stack integrity across procedural boundaries.
    *   **Key Challenge:** Preserving callee-saved registers (`$s0`–`$s7`) without introducing memory offsets or stack corruption.
    *   **Design Choice:** Implemented disciplined stack frame allocation and teardown protocols for all nested calls.

2. Analytical Documentation (`individualAssign1.txt` & `tpsAnswer.txt`)
Provides structured evaluations of hardware behavior and execution flows.
    *   **Key Challenge:** Explaining low-level register transformations and memory addressing clearly.
---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating advanced stack management and subroutine calls in MIPS assembly:

```s
# MIPS Assembly snippet demonstrating advanced procedure framing
.text
.globl advanced_proc
advanced_proc:
    # Prologue: Secure stack frame
    subu $sp, $sp, 12
    sw   $ra, 8($sp)
    sw   $s1, 4($sp)
    sw   $s0, 0($sp)
    
    # Procedure logic
    move $s0, $a0
    li   $s1, 1
    add  $v0, $s0, $s1
    
    # Epilogue: Restore registers and teardown frame
    lw   $s0, 0($sp)
    lw   $s1, 4($sp)
    lw   $ra, 8($sp)
    addu $sp, $sp, 12
    jr   $ra
```

---
## Key Technical Takeaways
  *   **System Integration:** Mastered the translation of complex control logic into reliable assembly subroutines.
  *   **Debugging Rigor:** Utilized systematic trace analysis to verify memory alignment and stack correctness.
---