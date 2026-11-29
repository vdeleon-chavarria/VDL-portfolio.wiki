# CSE141-Lab3-VDL
Lab 3: Gee Parser

## Course Information
**School:** University of California, Merced

**Course:** CSE 141 - Introduction to Compiler Construction

**Professor:** Pengfei Su

**Term:** Spring 2026

**Course Description:** Explores basic concepts and techniques in compiler construction. Examines topics such as, lexical analysis, finite automata, parsing, context-sensitive analysis, intermediate representation, code shape analysis, code optimizations, code generation, and register allocation.

---
## Overview

This lab focuses on developing a recursive descent parser for the Gee programming language using Python. The objective is to understand syntax analysis, context-free grammars, expression parsing, and the representation of programming language structures.

The project processes Gee source code by identifying tokens, validating statements against predefined grammar rules, and generating structured representations of expressions and control-flow statements. Through this exercise, I gained experience with recursive descent parsing, regular expressions, abstract syntax representations, indentation handling, and compiler fundamentals.

---
## Private Repository Structure

The original private workspace consists of the following components:

*   `gee.py` — Main Python implementation of lexical analysis, recursive descent parsing, expression structures, and statement processing.
*   `grammar.txt` — Defines the Gee programming language grammar using Wirth-style Backus-Naur Form (BNF).
*   `fact.gee.txt` — Sample program demonstrating variable assignments, arithmetic operations, and while loops.
*   `max.gee.txt` — Sample program demonstrating conditional statements and variable comparisons.
*   `test.gee.txt` — Sample program containing nested conditionals and expression evaluation.
*   `t0.gee.txt`, `t1.gee.txt`, `t2.gee.txt` — Additional sample programs used for parser testing.
*   `fact-out.txt`, `max-out.txt`, `test-out.txt` — Saved outputs demonstrating token processing and generated statement representations.

---
## Architectural Breakdown

1. Lexical Analysis & Token Recognition (`gee.py`)

The program processes Gee source code and identifies tokens using regular expressions.
    *   **Key Challenge:** Distinguishing identifiers, numbers, strings, operators, and special symbols during lexical analysis.
    *   **Design Choice:** Used Python's `re` module and a dedicated Lexer class to organize tokens and manage sequential input processing.

2. Grammar Recognition & Recursive Descent Parsing (`gee.py`, `grammar.txt`)

The parser validates source code by following predefined grammar production rules.
    *   **Key Challenge:** Recognizing nested expressions and statements while maintaining the correct operator precedence.
    *   **Design Choice:** Used recursive parsing functions corresponding to grammar rules to process arithmetic, relational, and logical expressions.

3. Expression & Statement Representation (`gee.py`)

The program organizes parsed expressions and statements into structured objects.
    *   **Key Challenge:** Representing complex expressions, assignments, conditionals, and loops in a consistent format.
    *   **Design Choice:** Used Python classes and inheritance to represent expression and statement types and generate readable output.

4. Indentation Handling & Control Flow (`gee.py`)

The parser processes indentation-based source code containing conditional statements and loops.
    *   **Key Challenge:** Identifying block boundaries and correctly processing nested control-flow structures.
    *   **Design Choice:** Applied indentation tracking and special block markers to represent changes in program structure.

5. Source Code Processing & Testing (`*.gee.txt`, `*-out.txt`)

The program processes sample Gee programs and generates structured parsing results.
    *   **Key Challenge:** Verifying correct recognition of assignments, expressions, loops, and nested conditionals.
    *   **Design Choice:** Used predefined source programs and saved output files to evaluate parser behavior.

---
## Clean Code Sample (Sanitized Concept)

The following simplified example demonstrates basic token recognition in Python without revealing the project's original parser, grammar rules, or statement-processing implementation.

```py
import re

# Basic token recognition example
sample = "value = 10"

tokens = re.findall(r"\w+|=", sample)

for token in tokens:
    print("Token:", token)
```

---
## Key Technical Takeaways

*   **Context-Free Grammars:** Practiced interpreting grammar productions written in Backus-Naur Form.
*   **Regular Expressions:** Applied pattern matching to identify tokens and programming language elements.
*   **Expression Parsing:** Explored arithmetic, relational, and logical expressions while maintaining operator precedence.
*   **Object-Oriented Programming:** Used Python classes and inheritance to organize expressions and statements.

---