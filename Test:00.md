
# # # **Maze Solving Project**

## **Overview**

This project implements a basic **maze-solving algorithm** using **Depth-First Search (DFS)**, serving as a prototype for a larger project. The goal of this project is to develop an efficient maze-solving system using advanced algorithms like **A* Search** and compare them with other algorithms such as **Breadth-First Search (BFS)** and **Dijkstra’s Algorithm**.

## Features
- **Basic Maze Solver**: The initial implementation uses **DFS** to find a path through a simple maze.
- **Maze Representation**: The maze is represented as a **2D grid**, where:
  - `1` = Free space
  - `5` = Blocked space
  - `4` = Start position
  - `9` = Exit position
- **Pathfinding**: The DFS algorithm explores neighboring cells in all four cardinal directions (up, down, left, right).

## Future Development
- **A* Search Integration**: Implement the **A* algorithm** for optimal pathfinding. A* will use both the **g-cost** (distance from the start) and the **h-cost** (heuristic estimate to the goal) to efficiently navigate the maze.
- **Enhanced Maze Structures**: Support for larger, more complex mazes, dynamic maze generation, and multiple exit points.
- **Visualization**: A graphical representation of the maze and pathfinding process to help visualize how the algorithms work.
- **Additional Algorithms**: Comparison of different pathfinding algorithms like **BFS**, **Greedy Search**, and **Dijkstra's Algorithm** for performance and efficiency analysis.

## Getting Started
To get started with the project:

1. Clone the repository:
   ```bash
   git clone https://github.com/username/maze-solving.git
   ```

2. Compile and run the program:
   - Navigate to the project directory and use your preferred C++ compiler to compile and run the program:
     ```bash
     g++ main.cpp -o mazeSolver
     ./mazeSolver
     ```

3. Explore the code and start modifying it to add new algorithms or improve performance.
