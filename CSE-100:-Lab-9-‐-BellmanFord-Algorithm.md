# CSE100-Lab9-VDL
Lab 09: Bellman-Ford Algorithm

## Course Information
**School:** University of California, Merced

**Course:** CSE 100 - Algorithm Design and Analysis

**Professor:** Hua Huang

**Term:** Fall 2025

**Course Description:** Introduction to the design and analysis of computer algorithms. Topics will include concepts of algorithm complexity, and various algorithmic design patterns like divide and conquer, dynamic programming and greedy algorithms. Also covers major algorithms and data structures for searching and sorting, graphs and some optimization techniques.

**Date of Assignment:** Nov 18, 2025

**Grade Received:** 100/100

---
## Overview
In this assignment, you are asked to implement the Bellman-Ford Algorithm which solves the single-source shortest-paths problem. Specifically, you are given as input a directed graph G = (V, E) with weight w(u, v) on each edge (u, v) ∈ E along with a source vertex s ∈ V . Edges may have negative weights.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `vdeleon-chavarria.cpp` — Main C++ implementation of the Bellman-Ford shortest-path algorithm.
*   `Makefile` — Automates the compilation process.
*   `Grade` — Bash script for automated testing.
*   `testfiles/` — Contains test inputs and expected outputs.
*   `result` — Stores testing results for comparison.
---
## Architectural Breakdown
1. Graph Representation (`vdeleon-chavarria.cpp`)
The program represents a weighted directed graph using an edge-based data structure.    *   **Key Challenge:** Managing weighted connections between vertices, including negative edge weights.
    *   **Design Choice:** Used C++ structures and STL vectors to organize graph edges and track shortest-path distances.

2. Shortest-Path Calculation
The program calculates the shortest distances from a designated source vertex using the Bellman-Ford algorithm.
    *   **Key Challenge:** Determining minimum distances while accounting for negative edge weights.
    *   **Design Choice:** Applied iterative edge relaxation to update distances and improve computational efficiency.

3. Negative-Cycle Detection & Testing
The program identifies negative-weight cycles reachable from the source and handles unreachable vertices.
    *   **Design Choice:** Used an additional verification step to detect negative-weight cycles and designated values for unreachable vertices.
    *   **Testing:** Validated shortest-path calculations and cycle detection using five predefined test cases.
---
## Clean Code Sample (Sanitized Concept)
The following simplified example demonstrates the general concept of representing weighted graph edges without revealing the project's Bellman-Ford implementation.

```cpp
#include <iostream>
#include <vector>

using namespace std;

// Basic representation of a weighted graph edge
struct Edge {
    int source;
    int destination;
    int weight;
};

int main() {
    vector<Edge> edges = {
        {0, 1, 5},
        {1, 2, -3},
        {2, 3, 4}
    };

    // Display weighted connections
    for (const Edge& edge : edges) {
        cout << edge.source << " -> "
             << edge.destination << " : "
             << edge.weight << endl;
    }

    return 0;
}
```

---
## Key Technical Takeaways
  *   **Graph Theory:** Strengthened my understanding of weighted directed graphs, shortest paths, and negative-weight cycles.
  *   **Bellman-Ford Algorithm:** Learned how iterative edge relaxation determines minimum distances from a source vertex.
  *   **Negative-Cycle Detection:** Explored how to identify cycles that prevent valid shortest-path calculations.
---