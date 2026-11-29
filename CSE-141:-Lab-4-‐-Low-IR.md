# CSE141-Lab4-VDL
Lab 4: Lowering to an Executable Intermediate Representation (IR)

## Course Information
**School:** University of California, Merced

**Course:** CSE 141 - Introduction to Compiler Construction

**Professor:** Pengfei Su

**Term:** Spring 2026

**Course Description:** Explores basic concepts and techniques in compiler construction. Examines topics such as, lexical analysis, finite automata, parsing, context-sensitive analysis, intermediate representation, code shape analysis, code optimizations, code generation, and register allocation.

---
## Overview

This lab focuses on implementing **Intermediate Representation (IR) lowering using Python** as part of the compiler construction process. The objective is to understand how high-level programming language structures are translated into lower-level instructions for execution and further optimization.

The project converts Abstract Syntax Tree (AST) representations into a simplified three-address Intermediate Representation (IR). The program processes expressions, variable assignments, conditional statements, loops, and function calls while preserving their original behavior. Through this exercise, I gained experience with compiler lowering, intermediate code generation, control-flow structures, recursive processing, and program interpretation.

---
## Private Repository Structure

The original private workspace consists of the following components:

*   `ast_nodes.py` — Defines Abstract Syntax Tree structures for functions, statements, expressions, and control-flow operations.
*   `ir.py` — Defines the Intermediate Representation instruction types used during code generation.
*   `lowering.py` — Implements the translation of AST structures into lower-level IR instructions.
*   `interpreter.py` — Executes generated IR instructions and manages program execution.
*   `main.py` — Provides the main interface for generating, displaying, and executing IR programs.
*   `examples.py` — Contains a sample program demonstrating function calls, recursion, and expression processing.
*   `test_lab4.py` — Contains automated tests for validating IR generation and execution behavior.

---
## Architectural Breakdown

1. Abstract Syntax Tree Representation (`ast_nodes.py`)

The program represents high-level programming language constructs using structured Python classes.
    *   **Key Challenge:** Organizing expressions, statements, functions, and control-flow structures for translation.
    *   **Design Choice:** Used object-oriented AST node definitions to represent different programming language elements.

2. Intermediate Representation & Instruction Design (`ir.py`)

The program defines a simplified instruction set for representing operations at a lower abstraction level.
    *   **Key Challenge:** Converting complex program structures into a consistent sequence of instructions.
    *   **Design Choice:** Used dedicated IR instruction classes for arithmetic operations, assignments, jumps, function calls, and returns.

3. AST Lowering & Code Generation (`lowering.py`)

The program translates AST nodes into executable intermediate instructions.
    *   **Key Challenge:** Preserving the original program's behavior while converting nested expressions and control-flow statements.
    *   **Design Choice:** Applied recursive lowering methods, temporary variables, and generated labels to organize intermediate instructions.

4. IR Interpretation & Execution (`interpreter.py`)

The interpreter processes generated IR instructions and simulates program execution.
    *   **Key Challenge:** Maintaining correct variable values, function execution, and control-flow transitions.
    *   **Design Choice:** Used instruction tracking, variable environments, and label-based branching to execute the intermediate representation.

5. Program Validation & Testing (`main.py`, `examples.py`, `test_lab4.py`)

The project includes example programs and automated tests for verifying compiler lowering behavior.
    *   **Key Challenge:** Ensuring that translated programs produce the expected results across different language constructs.
    *   **Design Choice:** Used predefined AST programs and automated assertions to evaluate arithmetic expressions, loops, conditionals, function calls, and recursion.

---
## Clean Code Sample (Sanitized Concept)

The following simplified example demonstrates the basic concept of representing instructions in Python without revealing the project's original lowering algorithms or intermediate code generation logic.

```python
# Generic instruction representation
class Instruction:
    def __init__(self, operation):
        self.operation = operation

    def display(self):
        print("Operation:", self.operation)

sample = Instruction("ADD")
sample.display()
```

---
## Key Technical Takeaways

*   **AST Lowering:** Learned how high-level program structures are translated into lower-level instructions.
*   **Intermediate Representation:** Gained experience working with simplified instruction formats and three-address code.
*   **Compiler Architecture:** Developed a deeper understanding of the transition from syntax representations to executable intermediate instructions.

---