# CSE100-Lab8-VDL
Lab 08: Strongly Connected Components

## Course Information
**School:** University of California, Merced

**Course:** CSE 100 - Algorithm Design and Analysis

**Professor:** Hua Huang

**Term:** Fall 2025

**Course Description:** Introduction to the design and analysis of computer algorithms. Topics will include concepts of algorithm complexity, and various algorithmic design patterns like divide and conquer, dynamic programming and greedy algorithms. Also covers major algorithms and data structures for searching and sorting, graphs and some optimization techniques.

**Date of Assignment:** Nov 10, 2025

**Grade Received:** 100/100

---
## Overview
A strongly connected component (SCC) of a directed graph G = (V, E) is defined as a maximal set of vertices C ⊆ V such that for every pair of vertices u and v in C, the two vertices are reachable from each other. In this lab assignment, you are asked to decompose a given directed graph G = (V, E) into a collection of SCCs.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `vdeleon-chavarria.cpp` — Main C++ implementation for identifying strongly connected components in directed graphs.
*   `Makefile` — Automates the compilation process.   
*   `Grade` — Bash script for automated testing.
*   `testfiles/` — Contains test inputs and expected outputs.
*   `result` — Stores testing results for comparison.
---
## Architectural Breakdown
1. Graph Representation (`vdeleon-chavarria.cpp`)
The program represents directed graphs using adjacency lists and manages vertex connections through STL containers.
    *   **Key Challenge:** Efficiently organizing graph relationships for traversal and connectivity analysis.
    *   **Design Choice:** Used nested vectors to represent directed edges and their reversed connections.

2. Strongly Connected Component Detection
The program identifies groups of vertices that are mutually reachable within a directed graph.
    *   **Key Challenge:** Correctly identifying connected components while accounting for edge direction.
    *   **Design Choice:** Applied a two-pass depth-first search approach based on Kosaraju's algorithm to determine strongly connected components.

3. Component Identification & Testing
The program assigns representative identifiers to vertices belonging to the same strongly connected component.
    *   **Design Choice:** Used vertex indexing and component tracking to produce consistent results.
    *   **Testing:** Validated graph connectivity and component identification using five predefined test cases.
---
## Clean Code Sample (Sanitized Concept)
The following simplified example demonstrates the general concept of representing a directed graph using adjacency lists without revealing the project's SCC detection algorithm.

```cpp
#include <iostream>
#include <vector>

using namespace std;

int main() {
    // Basic directed graph representation
    int vertices = 4;
    vector<vector<int>> graph(vertices);

    graph[0].push_back(1);
    graph[1].push_back(2);
    graph[2].push_back(3);

    // Display adjacency relationships
    for (int i = 0; i < vertices; i++) {
        cout << "Vertex " << i << ": ";

        for (int neighbor : graph[i]) {
            cout << neighbor << " ";
        }

        cout << endl;
    }

    return 0;
}
```

---
## Key Technical Takeaways
  *  **Graph Theory:** Strengthened my understanding of directed graphs, vertex connectivity, and strongly connected components.
  *   **Depth-First Search:** Applied recursive graph traversal techniques to explore vertex relationships.
  *   **Kosaraju's Algorithm:** Learned how multiple graph traversals can identify strongly connected components efficiently.
---