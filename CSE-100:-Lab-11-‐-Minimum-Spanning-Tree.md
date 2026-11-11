# CSE100-Lab11-VDL
Lab 11: Dynamic Programming - Matrix Chain Multiplication

## Course Information
**School:** University of California, Merced

**Course:** CSE 100 - Algorithm Design and Analysis

**Professor:** Hua Huang

**Term:** Fall 2025

**Course Description:** Introduction to the design and analysis of computer algorithms. Topics will include concepts of algorithm complexity, and various algorithmic design patterns like divide and conquer, dynamic programming and greedy algorithms. Also covers major algorithms and data structures for searching and sorting, graphs and some optimization techniques.

**Date of Assignment:** Dec 8, 2025

**Grade Received:** 100/100

---
## Overview
In the Minimum Spanning Tree problem, we are given as input an undirected graph G = (V, E) together with weight w(u, v) on each edge (u, v) ∈ E. The goal is to find a minimum spanning tree for G. Recall that we learned two algorithms, Kruskal’s and Prim’s in class. In this assignment, I was asked to implement Prim’s algorithm. The following is a pseudo-code of Prim’s algorithm.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `vdeleon-chavarria.cpp` — Main C++ implementation of Prim's Minimum Spanning Tree algorithm.
*   `Makefile` — Automates the compilation process.
*   `Grade` — Bash script for automated testing.
*   `testfiles/` — Contains test inputs and expected outputs.
*   `result` — Stores testing results for comparison.
---
## Architectural Breakdown
1. Graph Representation (`vdeleon-chavarria.cpp`)
The program represents a weighted, undirected graph using adjacency lists to organize vertices and their corresponding edge weights.
   *   **Key Challenge:** Efficiently managing weighted connections between vertices.
    *   **Design Choice:** Used C++ STL vectors and pairs to store graph relationships and edge weights.

2. Minimum Spanning Tree Construction
The program applies Prim's Algorithm to identify a minimum spanning tree using a greedy approach.
    *   **Key Challenge:** Selecting minimum-weight connections while preventing cycles.
    *   **Design Choice:** Used a min-priority queue to efficiently prioritize candidate vertices based on their connecting edge weights.

3. Vertex Tracking & Testing
The program tracks vertex connections to construct the minimum spanning tree and produces the resulting parent relationships.
    *   **Design Choice:** Maintained vertex states and parent information to organize the resulting tree.
    *   **Testing:** Validated the implementation using five predefined test cases and automated output comparisons.
---
## Clean Code Sample (Sanitized Concept)
The following simplified example demonstrates the general concept of representing a weighted, undirected graph without revealing the project's Prim's Algorithm implementation.

```cpp
#include <iostream>
#include <vector>
#include <utility>

using namespace std;

int main() {
    // Basic weighted graph representation
    int vertices = 4;

    vector<vector<pair<int, int>>> graph(vertices);

    // Example undirected connection
    graph[0].push_back({1, 5});
    graph[1].push_back({0, 5});

    cout << "Weighted graph initialized."
         << endl;

    return 0;
}
```

---
## Key Technical Takeaways
  *   **Graph Theory:** Strengthened my understanding of weighted, undirected graphs and minimum spanning trees.
  *   **Prim's Algorithm:** Learned how greedy algorithms construct minimum spanning trees by selecting minimum-weight connections.
  *   **Priority Queues:** Practiced using min-priority queues to efficiently manage candidate vertices.
  *   **Greedy Algorithms:** Explored how locally optimal decisions can produce a globally optimal minimum spanning tree.
---