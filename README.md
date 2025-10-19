# Light Up Puzzle Solver in Prolog

A complete **Prolog solver** for the single-player logic game *Light Up*.  
The project implements a full game engine and automatic solver using Prolog’s declarative reasoning and backtracking mechanisms.

---

## Overview
This project simulates and solves the **Light Up (Akari)** puzzle using logic programming principles.  
The game consists of placing lights on a grid so that all free cells are illuminated while respecting numerical wall constraints.  

**Language:** Prolog  
**Focus:** Logic programming, constraint satisfaction, recursive reasoning, and backtracking-based search  

---

## Features

### 1. Game Representation
The board is modeled through Prolog facts and dynamic predicates, allowing complete flexibility:
- Custom data structure for board size, wall positions, numbered walls, bulbs, and illuminated cells  
- Supports both **matrix-based** and **position-based** internal representations  
- Predicates for:
  - `empty_state/2` — create an empty board  
  - `set_walls/3` — place walls or numbered walls  
  - `get_board_size/2`, `is_wall/2`, `get_number/2` — query the board structure  

### 2. Light Mechanics
Implements the core rules of the game:
- `add_light/3` — place a bulb on the board  
- `is_lit/2` — determine whether a position is illuminated  
- Automatic propagation of light across rows and columns until a wall is reached  
- Prevents placing bulbs on walls or in already-lit cells  

### 3. Constraint Enforcement
Validates puzzle-specific conditions:
- Ensures each numbered wall has **exactly N bulbs** in its four orthogonal neighbors  
- Prevents multiple lights from illuminating each other  
- Tracks the current illumination state for all cells  

### 4. Backtracking Solver
A complete search-based solver using Prolog’s built-in inference engine:
- Recursively explores valid bulb placements  
- Uses **backtracking** to find all possible board solutions  
- Incorporates **heuristics** for efficient solving:
  - Prioritize numbered walls where remaining valid positions equal the required number of bulbs  
  - Place bulbs in cells that cannot be illuminated from elsewhere  

### 5. Solution Validation
- `is_solution/1` verifies that all constraints are satisfied  
- `solve/1` and `solve_plus/1` automatically generate a full valid configuration  

---

## Example Use Cases
- Automatically solve Light Up puzzles of various sizes  
- Validate player-generated solutions  
- Explore the use of logic programming for **constraint-based game solving**  

---

## Learning Outcomes
- Applied **declarative problem-solving** through Prolog’s unification and backtracking.  
- Modeled complex spatial and numerical constraints in a logic-based system.  
- Built a **constraint satisfaction solver** without explicit iteration or mutable state.  
- Demonstrated how **search heuristics** can improve performance in logic puzzles.  

---

## Project Structure
| File | Description |
|------|--------------|
| `lightup.pl` | Main implementation: board representation, lighting logic, constraint rules, and solver. |
| `util.pl` | Helper predicates for list and matrix manipulation. |
| `testing.pl` | Contains test cases and helper predicates for automated validation. |
