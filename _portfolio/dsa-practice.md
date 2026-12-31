---
title: "Data Structures and Algorithms Practice"
excerpt: "29 standalone C programs across 8 modules: file I/O, ciphers, LCRS trees, graph/state-space DFS, 8-Puzzle IDA*, TSP & Simulated Annealing, a 9-program maze benchmark (DFS/BFS/A*/Bidirectional A*/Q-Learning), and Dijkstra/A* routing."
collection: portfolio
order: 9
category: coursework
period: "Summer 2025 · Coursework"
tags:
  - C
  - Graph & Heuristic Search
  - Optimization
  - Reinforcement Learning
repo: "https://github.com/blossom-rt/dsa-practice"
highlight: "29 C Programs · 8 Modules · IDA*, Bidirectional A*, Q-Learning & Dijkstra"
---

Comprehensive hands-on practice repository for **Data Structures and Algorithms Comprehensive Practice** (freshman summer semester), comprising **29 standalone C programs** organized into **8 progressive modules** built from scratch without external algorithm libraries.

## Implemented Modules & Algorithms

| Module | Files | Core Data Structures & Algorithms Implemented |
| --- | :---: | --- |
| `01_FileIO` | 5 | Character/string file streams, binary `fwrite`/`fread`, and random-access positioning via `fseek` |
| `02_Encryption` | 2 | Caesar cipher (modular alphabet shift); multi-layer composite cipher (mod-256 shift + XOR, symmetric decryption) |
| `03_Tree` | 4 | Left-Child Right-Sibling (`firstChild`/`nextSibling` + `parent`) tree; recursive DFS search/preorder; explicit-stack parent backtracking vs. implicit-stack recursive path construction |
| `04_Search` | 4 | Adjacency-list graph DFS (recursive & explicit stack); 8-Puzzle blind DFS with cycle detection; 10×10 maze DFS comparison; Missionaries & Cannibals state-space search with linked-list deduplication |
| `05_HeuristicSearch` | 1 | **IDA\*** solver for 8-Puzzle using Manhattan distance heuristic (`f = g + h`), iterative threshold deepening, and parent-move pruning |
| `06_Optimization` | 2 | 10-city **TSP** hill-climbing local search (with custom Newton-Raphson square root); **Simulated Annealing** on the multimodal Rastrigin function (probabilistic uphill acceptance + step decay) |
| `07_Maze` | 9 | Difficulty-controlled maze generator (easy / complex / unsolvable) and a head-to-head 10×10 solver suite: explicit-stack **DFS**, shortest-path **BFS**, linked-list **Memory DFS**, **One-Way A\***, **Bidirectional A\***, A\* comparison harness, tabular **Q-Learning** (1,000 episodes, ε-greedy), and **Heuristic-Initialized RL** (Euclidean Q-init + ε decay) |
| `08_Application` | 2 | Multi-mode road navigation with **Dijkstra** (driving vs. walking weights across 4 road classes) and West-East gas pipeline routing with **A\*** jointly optimizing construction, 100-year maintenance, and pumping-station costs |

## Core Data Structures Built from Scratch

- Explicit stacks, circular queues, insertion-sorted priority queues, singly linked lists (for state deduplication and learned path memory), dynamic arrays, adjacency-list graphs, and Left-Child Right-Sibling trees, supplemented by study notes on min-heap core operations (`min_heap_core_operations.docx`).

## Repository

All 29 C source files, module documentation, and MinGW build instructions: [blossom-rt/dsa-practice](https://github.com/blossom-rt/dsa-practice).
