# CSE031-Project1-VDL
Project 1: Word Search Puzzle

## Course Information
**School:** University of California, Merced

**Course:** CSE 031 - Computer Organization and Assembly Language

**Professor:** Santosh Chandrasekhar

**Term:** Spring 2025

**Course Description:** Exposes students to the underlying structure of machines. Starting from C programming, pointers, data representation, MIPS instruction-set, Compilation process and down to Hardware implementation.

**Date of Assignment:** Mar 21, 2025

**Grade Received:** 100/100

---
## Overview
In this project, I used all the topics we have learned about C to write a program to solve Word Search Puzzles.
---
## Private Repository Structure
The original private workspace consists of the following components:
*   `wordsearch.c` — The core program engine handling matrix loading, grid traversal, and word matching logic.
*   `puzzle1.txt`, `puzzle2.txt`, & `puzzle3.txt` — Sample puzzle grid files containing character matrices for searching.
*   `test.exe` — Compiled executable utility for validating word search routines.
---
## Architectural Breakdown
1. Matrix Grid Parsing (`wordsearch.c`)
Reads character matrices dynamically from input files and stores them in memory.
    *   **Key Challenge:** Handling variable row and column dimensions without buffer overflows.
    *   **Design Choice:** Implemented robust file stream reading using `fscanf` alongside strict boundary validations.

1. Multi-Directional Search Engine (`wordsearch.c`)
Traverses the 2D grid across horizontal, vertical, and diagonal directions to locate target words.
    *   **Key Challenge:** Managing directional index offsets efficiently during traversal loops.
    *   **Design Choice:** Utilized coordinate offset arrays (`dx`, `dy`) to evaluate all 8 surrounding directions cleanly from any starting cell.
---
## Clean Code Sample (Sanitized Concept)
Below is an abstract example demonstrating directional coordinate traversal and grid bounds checking in C:

```c
#include <stdio.h>
#include <string.h>
#include <stdbool.h>

#define MAX_GRID 100

// Direction vectors for 8-way search (horizontal, vertical, diagonal)
int row_num[] = {-1, -1, -1, 0, 0, 1, 1, 1};
int col_num[] = {-1, 0, 1, -1, 1, -1, 0, 1};

/**
 * Checks if a given coordinate is within the matrix boundaries.
 */
bool is_valid(int row, int col, int max_rows, int max_cols) {
    return (row >= 0 && row < max_rows && col >= 0 && col < max_cols);
}

void search_word(char grid[MAX_GRID][MAX_GRID], int rows, int cols, const char *word) {
    int len = strlen(word);
    
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            if (grid[r][c] != word[0]) continue;
            
            // Try all 8 directions
            for (int dir = 0; dir < 8; dir++) {
                int k, curr_r = r, curr_c = c;
                
                for (k = 1; k < len; k++) {
                    curr_r += row_num[dir];
                    curr_c += col_num[dir];
                    
                    if (!is_valid(curr_r, curr_c, rows, cols) || grid[curr_r][curr_c] != word[k]) {
                        break;
                    }
                }
                
                if (k == len) {
                    printf("Found word '%s' starting at (%d, %d)\n", word, r, c);
                }
            }
        }
    }
}
```

---
## Key Technical Takeaways
  *   **File Stream Management:** Gained proficiency in parsing structured text files to build dynamic multi-dimensional matrices in C.
  *   **Algorithmic Traversal:** Mastered 8-way directional search indexing and boundary condition checking for matrix-based problems.
---