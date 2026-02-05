# Maze Pathfinding using Uniform Cost Search 

This repository contains my **AI lab work** where I implemented a **maze pathfinding algorithm** using **Uniform Cost Search (UCS)** in Python.

The goal is to find the **least-cost path** from a start position to a goal position in a grid-based maze with obstacles.

---

## What this project does

- Represents a maze as a **2D grid**
- Handles **blocked cells (obstacles)**
- Uses **Uniform Cost Search** to find the optimal path
- Tracks parents to reconstruct the final path
- Visualizes the maze and solution using an image

This project focuses on **understanding AI search fundamentals**, not performance optimization.

---

## Concepts used

- Uniform Cost Search (UCS)
- Priority Queue (`heapq`)
- Grid-based movement
- Path reconstruction
- Manhattan distance heuristic (for informed search ideas)
- Basic AI problem modeling

---

## Maze details

- `-1` → obstacle  
- `0` → free cell  
- Allowed moves:
  - Up
  - Down
  - Left
  - Right  
- Each move has a cost of `1`

---
