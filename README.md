# Offlines & Onlines — Level 2, Term 1 (BUET CSE)

My lab work from the first term of second year at BUET (January 2025 session):
advanced data structures and graph algorithms in C++ (**CSE 208**), and SQL / PL/SQL on
Oracle (**CSE 216**).

At BUET, an **offline** is a take-home assignment and an **online** is a timed task
solved in the lab. Most folders hold the assignment PDF next to my solution.

> **Status:** complete (Jun – Jul 2025). Coursework, kept for the record.

---

## CSE 208 — Data Structures and Algorithms II Sessional

### Offlines

| Folder | Assignment | What I built |
|---|---|---|
| `208/RB Tree` | Offline 1: Balanced BST | A **red–black tree** backing a flash-sale product catalogue: add, delete, look up and update stock by product ID, plus sorted traversal. Reads commands from `input.txt`; `color.hpp` prints red and black nodes in colour. |
| `208/Binomial Heap` | Offline 2: Advanced heaps | A **binomial min-heap** with insert, find-min, extract-min, decrease-key, delete and level-order printing, all in O(log n), driven by single-letter commands from `input.txt`. |
| `208/hashing/offline` | Offline 3: Hashing | A hash table storing 10,000 random words, comparing **separate chaining** (each bucket is a red–black tree), **linear probing** and **double hashing** under two hash functions. It measures collisions, average probes and search time as the load factor grows, before and after deletions. `2205063_report.pdf` has the results. |

### Topics and practice

| Folder | Topic | Contents |
|---|---|---|
| `208/graphs` | Graph traversal | BFS / DFS practice, including a bipartite check |
| `208/SSSP` | Single-source shortest paths | Dijkstra, Bellman–Ford, practice problems and three onlines |
| `208/APSP` | All-pairs shortest paths | Floyd–Warshall, Johnson's algorithm, negative-cycle detection, practice and two onlines |
| `208/MST` | Minimum spanning trees | Kruskal, Prim, the k-th smallest spanning tree, second-best MST, practice problems and an online |
| `208/Max-flow` | Network flow | Edmonds–Karp, two flow practice problems and onlines |
| `208/hashing/practice`, `onlines` | Hashing | hash-map problems (longest unique substring, subarray sums, duplicate subtrees, …) and the hashing onlines |
| `208/approx algo` | Approximation algorithms | greedy fractional knapsack, 2-approximate vertex cover, practice |

Folders and files tagged `21` or `17` (for example `Max-flow/onlines/21`, `hashing/practice/Aonline21.cpp`) are earlier batches' onlines that I solved for practice; `22` is my own batch's.

## CSE 216 — Database Sessional

| Folder | Contents |
|---|---|
| `216/3rd` | SQL query practice |
| `216/PL_SQL/Book` | PL/SQL exercises from the textbook (blocks, exception handling, …) |
| `216/PL_SQL/A online`, `17 onlines`, `21` | PL/SQL onlines: procedures, functions, cursors and triggers on the HR sample schema |

The SQL is written for **Oracle** (PL/SQL, `sysdate`, the HR schema).

## Running the code

Each C++ file is a standalone program. Folder names contain spaces, so quote paths, and
run from the program's own folder so it finds `input.txt`:

```bash
cd "208/RB Tree" && g++ -std=c++17 RBtree.cpp -o rbtree && ./rbtree
```

```bash
cd "208/hashing/offline" && g++ -std=c++17 -O2 main.cpp -o hashing && ./hashing
```

The SQL files run in SQL*Plus or SQL Developer against Oracle's HR schema.

## Notes

- A few practice files were adapted from online references and say so in their
  comments (for example, the HackerEarth links in `Max-flow`).
- Compiled `.exe` files and a `PL_SQL.zip` are committed alongside the sources. They
  aren't needed to build anything.
- Assignment PDFs belong to the course teachers and are included for context only.
  Please don't reuse these solutions for graded work.
