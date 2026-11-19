# CSE141-Lab1-VDL
Lab 1: Scanner Assignment

## Course Information
**School:** University of California, Merced

**Course:** CSE 141 - Introduction to Compiler Construction

**Professor:** Pengfei Su

**Term:** Spring 2026

**Course Description:** Explores basic concepts and techniques in compiler construction. Examines topics such as, lexical analysis, finite automata, parsing, context-sensitive analysis, intermediate representation, code shape analysis, code optimizations, code generation, and register allocation.

---
## Overview
This lab focuses on developing a lexical scanner using Java to recognize and process tokens from C source code. The objective is to understand lexical analysis, regular expressions, and the role of tokenization in the compilation process.

The project uses a scanner to identify programming language elements, including identifiers, reserved words, numbers, symbols, strings, and comments. It also generates modified C source files by transforming identifiers while preserving other recognized tokens. Through this exercise, I gained experience with lexical analysis, character processing, Java classes, regular expressions, and compiler fundamentals.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `A_partially_completed_scanner/Scanner.java` — Main program responsible for processing input files and generating modified C source files.
*   `A_partially_completed_scanner/Scan.java` — Handles character-by-character input processing and token extraction.
*   `A_partially_completed_scanner/RegularExpressions.java` — Implements recognition rules for different token categories.
*   `A_partially_completed_scanner/Token.java` — Classifies recognized tokens according to their corresponding categories.
*   `A_partially_completed_scanner/TokenNames.java` — Defines token categories using a Java enumeration.
*   `A_partially_completed_scanner/Pair.java` — Provides a generic structure for storing token information.
*   `A_partially_completed_scanner/*.class` — Compiled Java class files.
*   `all_tests/` — Contains C source files and sample generated outputs used for testing.

---
## Architectural Breakdown
1. Lexical Recognition (`RegularExpressions.java`, `Token.java`)
The program identifies different programming language elements based on predefined lexical rules.
    *   **Key Challenge:** Distinguishing between identifiers, reserved words, numbers, symbols, strings, and comments.
    *   **Design Choice:** Used character validation, string comparisons, and prioritized token classification to recognize lexical elements.

2. Character Processing & Tokenization (`Scan.java`)
The scanner reads source files and extracts valid tokens for further processing.
    *   **Key Challenge:** Identifying token boundaries while processing source code character by character.
    *   **Design Choice:** Used buffered character tracking and token recognition methods to manage input and preserve unprocessed characters.

3. Source Code Transformation (`Scanner.java`)
The application processes recognized tokens and generates a modified C source file.
    *   **Key Challenge:** Modifying selected identifiers without changing unrelated programming language elements.
    *   **Design Choice:** Applied token-based processing and conditional transformations to generate new source files.

4. Token Data Management & Testing (`Pair.java`, `TokenNames.java`, `all_tests/`)
The program organizes token information and provides sample C programs for validating scanner behavior.
    *   **Key Challenge:** Maintaining consistent token classification across different source code structures.
    *   **Design Choice:** Used Java generics, enumerations, and predefined test programs to organize and evaluate token-processing behavior.

---
## Clean Code Sample (Sanitized Concept)
The following simplified example demonstrates basic character classification in Java without revealing the project's original scanner or tokenization implementation.

```java
public class CharacterExample {
    public static void main(String[] args) {
        char sample = 'A';

        if (Character.isLetter(sample)) {
            System.out.println("Letter detected");
        } else {
            System.out.println("Other character");
        }
    }
}
```

---
## Key Technical Takeaways
  *   **Compiler Fundamentals:** Strengthened my understanding of lexical analysis and its role in the compilation process.
  *   **Lexical Scanning:** Learned how source code is processed and divided into recognizable tokens.
  *   **Regular Expressions:** Practiced implementing lexical recognition rules for programming language elements.
  *   **Token Classification:** Gained experience distinguishing identifiers, reserved words, numbers, symbols, strings, and comments.
---