# CSE108-Lab1-VDL
Lab 1: Python Practice

## Course Information
**School:** University of California, Merced

**Course:** CSE 108 - Full Stack Web Development

**Professor:** Ammon Hepworth

**Term:** Fall 2025

**Course Description:** Explores topics related to both front end and backend web development including web security, scalable architecture, web frameworks, databases, and object relational mappers.

**Date of Assignment:** Sep 16, 2025

**Grade Received:** 100/100

---
## Overview
This lab focuses on strengthening fundamental Python programming skills through a series of exercises involving user input, file handling, string manipulation, object-oriented programming, and data management.

The objective is to develop Python programs that perform numerical calculations, process text files, organize course information, and manage student grades. Through this exercise, I gained experience with Python functions, loops, conditional statements, classes, dictionaries, JSON serialization, and exception handling.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `Q1.py` — Implements numerical input processing and arithmetic operations.
*   `Q2.py` — Handles user input validation and repetitive text file generation.
*   `Q3.py` — Performs text processing and word-frequency analysis.
*   `Q4.py` — Uses object-oriented programming to organize and format course information.
*   `Q5.py` — Implements a menu-driven student grade management system.
*   `classesInput.txt` — Contains sample course information used for processing.
*   `formatted_schedule.txt` — Stores formatted course schedule information.
*   `grades.txt` — Stores student grade records using JSON formatting.
*   `PythonSummary.txt` — Provides sample text for word-frequency analysis.
*   `CompletedPunishment.txt` — Contains generated text output.
---
## Architectural Breakdown
1. Numerical Processing & Input Validation (`Q1.py` & `Q2.py`)
The programs demonstrate basic numerical operations, user interaction, and file output.
    *   **Key Challenge:** Processing user input while maintaining correct program behavior.
    *   **Design Choice:** Used Python functions, loops, conditional statements, and basic validation techniques.

2. Text Processing & File Handling (`Q3.py`)
The program analyzes text files to identify and count occurrences of specific words.
    *   **Key Challenge:** Accurately matching words despite differences in capitalization and punctuation.
    *   **Design Choice:** Applied string normalization and file-reading techniques to process text consistently.

3. Object-Oriented Programming (`Q4.py`)
The program organizes course information using Python classes and generates formatted schedules.
    *   **Key Challenge:** Managing multiple course attributes while producing organized output.
    *   **Design Choice:**Used classes, object attributes, and methods to structure course information.

4. Student Grade Management (`Q5.py`)
The program provides a command-line interface for managing student grade records.
    *   **Key Challenge:** Maintaining accurate records across multiple program executions.
    *   **Design Choice:** Used Python dictionaries and JSON serialization to implement basic Create, Read, Update, and Delete (CRUD) operations.
---
## Clean Code Sample (Sanitized Concept)
The following simplified example demonstrates basic Python functions and dictionary operations without revealing the project's original implementation.

```py
# Basic dictionary management example

def add_record(records, key, value):
    records[key] = value

def display_records(records):
    for key, value in records.items():
        print(f"{key}: {value}")

def main():
    records = {}

    add_record(records, "Item A", 10)
    add_record(records, "Item B", 20)

    display_records(records)

if __name__ == "__main__":
    main()
```

---
## Key Technical Takeaways
  *   **Python Fundamentals:** Strengthened my understanding of functions, loops, conditional statements, and user input.
  *   **Object-Oriented Programming:** Used Python classes, constructors, attributes, and methods to organize structured information.
  *   **Data Structures:** Gained experience with lists and dictionaries for managing collections of data.
---