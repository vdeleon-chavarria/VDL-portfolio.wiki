# CSE100-Lab7-VDL
Lab 07: Hash Table with Chaining

## Course Information
**School:** University of California, Merced

**Course:** CSE 100 - Algorithm Design and Analysis

**Professor:** Hua Huang

**Term:** Fall 2025

**Course Description:** Introduction to the design and analysis of computer algorithms. Topics will include concepts of algorithm complexity, and various algorithmic design patterns like divide and conquer, dynamic programming and greedy algorithms. Also covers major algorithms and data structures for searching and sorting, graphs and some optimization techniques.

**Date of Assignment:** Nov 3, 2025

**Grade Received:** 100/100

---
## Overview
In this assignment, I implemented a hash table that handles collisions by chaining. I had to use linked lists, either from the Standard Template Library (STL) (recommended) or by implementing my own. For usage of STL, refer – for instance – to [http://www.cppreference.com/](http://www.cppreference.com/).

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `vdeleon-chavarria.cpp` — Main C++ implementation of the hash table and its operations.
*   `Makefile` — Automates the compilation process.   
*   `Grade` — Bash script for automated testing.
*   `testfiles/` — Contains test inputs and expected outputs.
*   `result` — Stores testing results for comparison.
---
## Architectural Breakdown
1. Hash Table Structure (`vdeleon-chavarria.cpp`)
The program implements a hash table using a vector of linked lists to organize integer keys.
    *   **Key Challenge:** Handling hash collisions without losing existing elements.
    *   **Design Choice:** Used separate chaining with STL containers to manage keys sharing the same hash index.

2. Hash Table Operations
The program supports insertion, searching, and deletion of integer keys.
    *   **Key Challenge:** Maintaining correct behavior when multiple keys occupy the same bucket.
    *   **Design Choice:** Applied linked-list traversal and iterator-based operations to manage stored elements.

3. Input Processing & Testing
The program processes user commands and produces formatted results.
    *   **Design Choice:** Used a command-driven interface to manage operations.
    *   **Testing:** Validated program behavior using predefined test cases and automated output comparisons.
---
## Clean Code Sample (Sanitized Concept)
Below is a simplified example that demonstrates the general concept of hash-based indexing without revealing the project's implementation.

```cpp
#include <iostream>

using namespace std;

// Demonstrates basic hash index calculation
int calculateHash(int key, int tableSize) {
    return key % tableSize;
}

int main() {
    int key = 25;
    int tableSize = 10;

    cout << "Hash Index: "
         << calculateHash(key, tableSize)
         << endl;

    return 0;
}
```

---
## Key Technical Takeaways
  *  **Hash Tables:** Learned how hash functions organize data for efficient access and modification.
  *   **Collision Resolution:** Applied separate chaining to handle multiple keys mapping to the same bucket.
  *   **Algorithmic Efficiency:** Explored the average-case and worst-case performance of common hash table operations.
---