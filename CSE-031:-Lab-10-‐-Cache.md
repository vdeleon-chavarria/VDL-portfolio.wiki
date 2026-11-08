# CSE031-Lab10-VDL
Lab 10: Cache

## Course Information
**School:** University of California, Merced

**Course:** CSE 031 - Computer Organization and Assembly Language

**Professor:** Santosh Chandrasekhar

**Term:** Spring 2025

**Course Description:** Exposes students to the underlying structure of machines. Starting from C programming, pointers, data representation, MIPS instruction-set, Compilation process and down to Hardware implementation.

**Date of Assignment:** Apr 29, 2025

**Grade Received:** 18/20

---
## Overview
In this lab, I investigated how cache is organized in a CPU.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `individualAssign1.txt` — Final individual assignment evaluations and architectural reflections.
*   `tpsAnswers.txt` — Technical analysis and conceptual write-ups regarding hardware integration and processor performance.
---
## Architectural Breakdown
1. System Integration Analysis (`individualAssign1.txt`)
Evaluates end-to-end hardware-software interface patterns studied throughout the course. 
    *   **Key Challenge:** Synthesizing complex concepts from C compilation down to bare-metal MIPS hardware implementation.
    *   **Design Choice:** Documented structured analytical frameworks to explain architectural bottlenecks and instruction pipelining.

2. Technical Problem Solving (`tpsAnswers.txt`)
Provides rigorous documentation of debugging strategies and optimization paths.
    *   **Key Challenge:** Articulating low-level register allocation strategies and memory layouts clearly.
---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating final system subroutine structuring and return protocols in MIPS assembly:

```s
# MIPS Assembly snippet demonstrating terminal subroutine integration
.text
.globl final_system_routine
final_system_routine:
    # Prologue: Secure execution frame
    subu $sp, $sp, 8
    sw   $ra, 4($sp)
    sw   $s0, 0($sp)
    
    # Core execution sequence
    li   $v0, 0
    
    # Epilogue: Restore state and return
    lw   $s0, 0($sp)
    lw   $ra, 4($sp)
    addu $sp, $sp, 8
    jr   $ra
```

---
## Key Technical Takeaways
  *   **Comprehensive Architecture Mastery:** Solidified full-stack understanding of how high-level C code compiles down to executable machine instructions and hardware states.
  *   **Technical Communication:** Enhanced documentation precision through rigorous individual assignments and technical analyses.
---