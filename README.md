# Analysis and Design of Algorithms (ADA) Lab

Welcome to the ADA Lab repository! This collection of C programs is designed to help students understand and implement fundamental algorithms efficiently.

## 📚 Overview

This repository contains implementations of classic algorithms covering Graph Theory, Dynamic Programming, Greedy approaches, Sorting, and Backtracking. Each program is self-contained and demonstrates a specific algorithmic concept.

## 📂 Project Structure

```text
ADA/
├── 01_kruskals.c           # Minimum Cost Spanning Tree using Kruskal's Algorithm
├── 02_prims.c              # Minimum Cost Spanning Tree using Prim's Algorithm
├── 03a_floyds.c            # All-Pairs Shortest Paths using Floyd's Algorithm
├── 03b_warshalls.c         # Transitive Closure using Warshall's Algorithm
├── 04_dijkstra.c           # Shortest Paths using Dijkstra's Algorithm
├── 05_topological_sort.c   # Topological Ordering of Vertices
├── 06_0_1_knapsack.c       # 0/1 Knapsack Problem (Dynamic Programming)
├── 07_greedy_knapsack.c    # Discrete/Continuous Knapsack (Greedy Method)
├── 08_subset_sum.c         # Subset Sum Problem
├── 09_selection_sort.c     # Selection Sort with Complexity Analysis
├── 10_quick_sort.c         # Quick Sort with Complexity Analysis
├── 11_merge_sort.c         # Merge Sort with Complexity Analysis
├── 12_n_queens.c           # N-Queen's Problem (Backtracking)
├── output/                 # compiled executables (ignored in git)
├── .gitignore              # git ignore configuration
└── README.md               # This file
```

## 🚀 Getting Started

### Prerequisites

You need a C compiler (like GCC) installed on your system.

### Compilation

You can compile individual files using `gcc`:

```bash
gcc 01_kruskals.c -o output/01_kruskals
```

### Running

After compilation, execute the generated binary from the output folder:

**Windows:**

```bash
./output/01_kruskals.exe
```

**Linux/Mac:**

```bash
./output/01_kruskals
```

## 📝 Algorithm Descriptions

### Graph Algorithms

* **Kruskal's & Prim's**: Find the Minimum Spanning Tree (MST) of a graph, connecting all vertices with the minimum possible total edge weight.
* **Floyd's**: Computes shortest paths between all pairs of nodes.
* **Warshall's**: Determines if there is a path between any two nodes (Transitive Closure).
* **Dijkstra's**: Finds the shortest path from a single source node to all other nodes.
* **Topological Sort**: Linearly orders vertices in a directed acyclic graph (DAG) such that for every directed edge u -> v, vertex u comes before v.

### Optimization Problems

* **Knapsack Problem**:
  * **0/1 (Dynamic Programming)**: Items cannot be broken; either take it or leave it. maximize value for a given weight.
  * **Greedy**: Items can be broken (continuous); take the item with the highest value-to-weight ratio first.
* **Subset Sum**: Finds a subset of elements that add up to a specific target sum.

### Sorting & Analysis

* **Selection Sort**: Repeatedly finds the minimum element and puts it at the beginning. Simple but inefficient ($O(n^2)$).
* **Quick Sort**: Divide-and-conquer algorithm that picks a pivot and partitions the array. Very efficient on average ($O(n \log n)$).
* **Merge Sort**: Divide-and-conquer algorithm that divides the array into halves, sorts them, and merges them. Stable sort with $O(n \log n)$ complexity.

### Backtracking

* **N-Queens**: Places N chess queens on an N×N chessboard so that no two queens threaten each other.

---
Happy Coding! 👨‍💻👩‍💻
