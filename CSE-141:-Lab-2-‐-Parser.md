# CSE141-Lab2-VDL
Lab 2: Parser Assignment

## Course Information
**School:** University of California, Merced

**Course:** CSE 141 - Introduction to Compiler Construction

**Professor:** Pengfei Su

**Term:** Spring 2026

**Course Description:** Explores basic concepts and techniques in compiler construction. Examines topics such as, lexical analysis, finite automata, parsing, context-sensitive analysis, intermediate representation, code shape analysis, code optimizations, code generation, and register allocation.

---
## Overview

This lab focuses on developing a recursive descent parser using C++ to analyze the syntax of C-like source code. The objective is to understand syntax analysis, context-free grammars, LL(1) parsing, and the role of parsers in the compilation process.

The project builds upon lexical analysis by using a scanner to tokenize source code before validating its structure against predefined grammar rules. The program identifies valid syntax, detects parsing errors, and counts variables, functions, and statements. Through this exercise, I gained experience with recursive descent parsing, grammar production rules, FIRST_PLUS sets, token management, and compiler architecture.

---
## Private Repository Structure

The original private workspace consists of the following components:

*   `C++/src/parser.cpp` — Main implementation of the recursive descent parser and grammar validation.
*   `C++/src/scanner.cpp` — Performs lexical analysis and generates tokens from source code.
*   `C++/src/first_plus.cpp` — Defines FIRST_PLUS sets used to determine valid grammar productions.
*   `C++/src/token.cpp` — Implements token representation and classification.
*   `C++/src/parse_main.cpp` — Main program responsible for file processing, scanning, parsing, and reporting results.
*   `C++/include/` — Contains header files defining parser, scanner, token, and grammar-related interfaces.
*   `C++/Makefile` — Automates compilation of the C++ source files.
*   `grammarLL1.txt` — Documents the LL(1) grammar, production rules, and associated FIRST_PLUS sets.
*   `test/` — Contains sample C programs used to evaluate syntax recognition and error detection.

---
## Architectural Breakdown

1. Lexical Analysis & Token Management (`scanner.cpp`, `token.cpp`)

The program processes source code and converts recognized programming language elements into tokens for syntax analysis.
    *   **Key Challenge:** Accurately identifying tokens while preserving their order and classification.
    *   **Design Choice:** Used a dedicated scanner and token structures to separate lexical analysis from syntax validation.

2. Grammar Recognition & FIRST_PLUS Sets (`first_plus.cpp`, `grammarLL1.txt`)

The program uses predefined grammar rules to determine valid source code structures.
    *   **Key Challenge:** Selecting the appropriate grammar production based on the current input token.
    *   **Design Choice:** Applied FIRST_PLUS sets and LL(1) grammar principles to guide parsing decisions.

3. Recursive Descent Parsing (`parser.cpp`)

The parser validates source code by recursively processing grammar productions and checking token sequences.
    *   **Key Challenge:** Recognizing nested language constructs while detecting invalid syntax.
    *   **Design Choice:** Used recursive functions corresponding to grammar rules and maintained parsing states to track successful or unsuccessful analysis.

4. Syntax Validation & Testing (`parse_main.cpp`, `test/`)

The application processes source files and reports parsing results, including counts of recognized program structures.
    *   **Key Challenge:** Distinguishing valid programs from malformed input while producing consistent results.
    *   **Design Choice:** Integrated lexical scanning, recursive parsing, error reporting, and predefined test programs to evaluate correctness.

---
## Clean Code Sample (Sanitized Concept)

The following simplified example demonstrates basic token classification in C++ without revealing the project's original recursive descent parser or grammar implementation.

```cpp
#include <iostream>
#include <string>

using namespace std;

int main() {
    string token = "example";

    // Basic token classification
    if (!token.empty()) {
        cout << "Token recognized: " << token << endl;
    }

    return 0;
}
```

---
## Key Technical Takeaways

*   **Recursive Descent Parsing:** Learned how recursive functions can validate source code against context-free grammar rules.
*   **LL(1) Grammars:** Practiced using FIRST_PLUS sets to determine valid grammar productions.
*   **Lexical Analysis:** Gained experience integrating tokenization with syntax validation.

---