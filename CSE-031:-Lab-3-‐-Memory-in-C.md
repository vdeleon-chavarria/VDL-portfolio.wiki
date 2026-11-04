# CSE031-Lab1-VDL
Lab 01: Introduction to C

## Course Information
**School:** University of California, Merced

**Course:** CSE 031 - Computer Organization and Assembly Language

**Professor:** Santosh Chandrasekhar

**Term:** Spring 2025

**Course Description:** Exposes students to the underlying structure of machines. Starting from C programming, pointers, data representation, MIPS instruction-set, Compilation process and down to Hardware implementation.

**Date of Assignment:** Mar 6, 2025

**Grade Received:** 20/20

---
## Overview
In this lab, I investigated some interesting facts about how C interacts with memory. I continue to practice the use of pointers to access memory.

I referred to chapters 5 and 6 of K&R for references on pointers.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `array.c` — Implements dynamic array manipulation and element processing routines.
*   `cyclic_ll.c` — Detects cycles within linked list structures using pointer traversal algorithms.
*   `mem.c` — Explores dynamic memory allocation patterns and heap management.
*   `NodeStruct.c` — Defines custom struct layouts and node manipulation handlers.
*   `tpsAnswers.txt` — Technical analysis and conceptual write-ups regarding memory layouts and pointer constraints.

---
## Architectural Breakdown
1. Dynamic Array Handling (`array.c`)
Manages runtime memory allocation and safe element processing for array datasets.
    * **Key Challenge:** Preventing heap corruption and ensuring proper buffer sizing during runtime allocation.
    * **Design Choice:** Utilized `malloc` and `free` correctly to manage memory life cycles without leaks.

2. Cyclic Linked List Detection (`cyclic_ll.c`)
Evaluates linked list integrity to identify structural cycles.
    * **Key Challenge:** Detecting loops efficiently without causing infinite traversal loops.
    * **Design Choice:** Implemented a two-pointer tortoise-and-hare traversal algorithm to identify structural loops securely.

3. Node Structs and Memory Management (`NodeStruct.c` & `mem.c`)
Constructs linked nodes and custom data types in C.
    * **Key Challenge:** Aligning data structures correctly within memory and managing nested pointers.

---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating linked list cycle detection patterns used in `cyclic_ll.c`:

```c
#include <stdio.h>
#include <stdbool.h>

struct Node {
    int value;
    struct Node *next;
};

/**
 * Detects whether a linked list contains a cycle using fast and slow pointers.
 */
bool has_cycle(struct Node *head) {
    if (head == NULL) {
        return false;
    }
    
    struct Node *slow = head;
    struct Node *fast = head;
    
    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
        
        if (slow == fast) {
            return true; // Cycle detected
        }
    }
    
    return false; // No cycle
}
```

---
## Key Technical Takeaways
  *   **Heap Memory Management:** Gained hands-on experience using `malloc`, `calloc`, and `free` to prevent memory leaks and handle runtime allocations.
  *   **Advanced Data Structures:** Implemented complex pointer-based logic to traverse, validate, and manipulate custom structs and linked lists.
---