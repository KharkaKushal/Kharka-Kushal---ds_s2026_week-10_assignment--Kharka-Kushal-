# Week 10 Assignment: Haunted Hotel Sweep

## Overview

This project implements graph traversal algorithms (BFS and DFS) for a haunted hotel navigation system. The hotel is represented as a graph where rooms are nodes and corridors are edges.

## Features

- **Graph Representation**: Hotel areas as adjacency list (dictionary mapping area names to connected neighbors)
- **BFS (Breadth-First Search)**: Finds shortest path and returns visit order
- **DFS (Depth-First Search)**: Explores depth-first and returns visit order
- **Path Finding**: Checks if a path exists between two areas
- **Reachable Areas Count**: Counts all areas reachable from a starting point (stretch goal)

## Functions

| Function | Description |
|----------|-------------|
| `get_neighbors(graph, area)` | Returns list of connected neighbors for an area |
| `has_path(graph, start, target)` | Returns True if path exists between start and target |
| `bfs_order(graph, start)` | Returns BFS traversal order from start |
| `dfs_order(graph, start)` | Returns DFS traversal order from start |
| `count_reachable_areas(graph, start)` | Returns count of all reachable areas from start |

## Complexity

| Function | Time | Space |
|----------|------|-------|
| `get_neighbors` | O(1) | O(1) |
| `has_path` | O(V + E) | O(V) |
| `bfs_order` | O(V + E) | O(V) |
| `dfs_order` | O(V + E) | O(V) |
| `count_reachable_areas` | O(V + E) | O(V) |

Where V = number of vertices (areas), E = number of edges (corridors)

## Running Tests

```bash
cd week-10-haunted-hotel-sweep-KharkaKushal
python -m pytest tests/ -v
```

All 18 tests pass including edge cases:
- Empty graph
- Missing start/target areas
- Start equals target
- Disconnected components
- Cycles in graph
- Areas with no neighbors

## Project Structure

```
week10/
├── README.md                                    # This file
└── week-10-haunted-hotel-sweep-KharkaKushal/   # Assignment directory
    ├── src/
    │   ├── __init__.py
    │   └── challenges.py                       # Implementation
    ├── tests/
    │   └── test_challenges.py                  # Test suite
    ├── HOMEWORK_BRIEF.md                       # Assignment requirements
    ├── pytest.ini                              # Test configuration
    └── README.md                               # Template README
```