# CSE141-Lab5-VDL
Lab 5: Register Allocation

## Course Information
**School:** University of California, Merced

**Course:** CSE 141 - Introduction to Compiler Construction

**Professor:** Pengfei Su

**Term:** Spring 2026

**Course Description:** Explores basic concepts and techniques in compiler construction. Examines topics such as, lexical analysis, finite automata, parsing, context-sensitive analysis, intermediate representation, code shape analysis, code optimizations, code generation, and register allocation.

---
## Overview

This lab focuses on implementing register allocation using Python as part of the compiler construction process. The objective is to understand how compilers assign virtual registers to physical registers while managing limited hardware resources.

The project builds upon Intermediate Representation (IR) by analyzing control flow, determining variable liveness, constructing interference graphs, and assigning registers through graph coloring. The program also handles register spilling when the number of available physical registers is insufficient. Through this exercise, I gained experience with control-flow analysis, dataflow algorithms, graph theory, register allocation, and target code generation.

---
## Private Repository Structure

The original private workspace consists of the following components:

*   `allocator.py` — Implements control-flow analysis, liveness analysis, interference graph construction, and register allocation.
*   `codegen.py` — Translates intermediate instructions into target-level instructions using assigned registers.
*   `ir.py` — Defines the Intermediate Representation structures used throughout the program.
*   `ir_utils.py` — Provides utility functions for identifying register usage and definitions.
*   `ir_interpreter.py` — Executes intermediate instructions to verify program behavior.
*   `target.py` — Defines target instructions and a virtual machine for executing generated code.
*   `main.py` — Provides the command-line interface for running register allocation and displaying results.
*   `examples.py` — Contains sample programs demonstrating expressions, branches, loops, and register pressure.
*   `printer.py` — Formats intermediate instructions, analysis results, register assignments, and target code.
*   `test_lab5.py` — Contains automated tests for validating register allocation and execution behavior.

---
## Architectural Breakdown

1. Control-Flow Graph Construction (`allocator.py`)

The program analyzes intermediate instructions to identify possible execution paths.
    *   **Key Challenge:** Representing sequential execution, conditional branches, and loops accurately.
    *   **Design Choice:** Used instruction indexing and successor relationships to construct a Control-Flow Graph (CFG).

2. Variable Liveness Analysis (`allocator.py`, `ir_utils.py`)

The program determines which virtual registers contain values needed during future execution.
    *   **Key Challenge:** Tracking register usage across different control-flow paths.
    *   **Design Choice:** Applied backward dataflow analysis to calculate live-in and live-out register sets.

3. Interference Graph & Register Allocation (`allocator.py`)

The program identifies conflicting virtual registers and assigns available physical registers.
    *   **Key Challenge:** Preventing simultaneously needed values from occupying the same physical register.
    *   **Design Choice:** Constructed an interference graph and applied greedy graph coloring to allocate registers.

4. Register Spilling & Target Code Generation (`codegen.py`, `target.py`)

The program handles situations where there are not enough physical registers and generates target-level instructions.
    *   **Key Challenge:** Preserving program behavior when register demand exceeds available hardware resources.
    *   **Design Choice:** Used spill locations and load/store instructions to manage values that cannot remain in physical registers.

5. Program Execution & Testing (`main.py`, `examples.py`, `test_lab5.py`)

The project includes example programs and automated tests for evaluating register allocation correctness.
    *   **Key Challenge:** Ensuring generated target instructions produce results consistent with the original intermediate representation.
    *   **Design Choice:** Compared IR and target execution results while testing branches, loops, register conflicts, and high register pressure.

---
## Clean Code Sample (Sanitized Concept)

The following simplified example demonstrates the basic concept of assigning virtual registers to physical registers without revealing the project's original allocation algorithms or graph-coloring implementation.

```python
# Generic register assignment example
virtual_registers = ["a", "b", "c"]
physical_registers = ["R0", "R1", "R2"]

for virtual, physical in zip(virtual_registers, physical_registers):
    print(f"{virtual} -> {physical}")
```

---
## Key Technical Takeaways

*   **Control-Flow Graphs:** Learned how instruction dependencies and branching paths are represented during compilation.
*   **Graph Coloring:** Applied greedy graph-coloring techniques to assign physical registers.
*   **Register Spilling:** Explored how compilers manage limited registers using additional storage locations.

---