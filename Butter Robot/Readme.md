# Butter Robot: Solving a Sokoban-Style Puzzle with Search

## 1. Problem Definition

### 1.1 Background

A company that makes home dining tables has a problem: its tables are so large that customers cannot reach the butter plates in the middle. To fix this, the company commissions a robot that delivers a butter plate to whoever needs it.

A prototype robot has already been built. Its hardware is complete, but it has no search component. Our task is to **design and implement the search algorithms** that let the robot deliver every butter plate to its target while **spending as little battery as possible**.

### 1.2 Environment

The table is modeled as a rectangular grid of `n` rows and `m` columns. Each cell contains:

| Symbol | Meaning |
|--------|---------|
| number (e.g. `1`, `2`) | Cost (battery use) of moving through that cell |
| `r` | Robot's starting cell (written after the cost, e.g. `1r`) |
| `b` | A butter plate (e.g. `2b`) |
| `p` | A target cell where a butter plate must end up (e.g. `1p`) |
| `x` | Obstacle. The robot must never move into it |

The environment is **fully observable**: the robot sees the whole table.

### 1.3 Robot Rules and Constraints

1. The robot can only **push** a butter plate. It cannot pull it or carry it.
2. The robot can push **only one** plate at a time. It cannot push two plates in a row.
3. The robot has exactly four actions, each moving it one cell:
   - `U`: up
   - `D`: down
   - `L`: left
   - `R`: right
4. The robot may not move other food items or obstacles on the table.
5. Neither the robot nor a butter plate may fall off the table.
6. Once a butter plate has been placed on a target, the robot may not move it again.

### 1.4 Goal

Move **every butter plate onto a target cell** with the **minimum total movement cost**. If this is impossible, report failure.

### 1.5 Input Format

- **Line 1:** two integers, `n m` (number of rows and number of columns).
- **Next `n` lines:** `m` space-separated tokens each, describing the grid as in the table above.

**Example input:**

```
6 10
1r 1 1 1 x x 1 1 1 1
1 x 1 1 2 2 1 1 1 1
x 1 1 2b 2 2 2b 1 x x
x 1 1 x x 2 2 1 1p x
1 1 1 1 2 2 1 1 1 1
1 1 1 1 x 1p x 1 1 1
```

Visual version of the same grid (light brown = cost 1, pink = cost 2):

```
R . . . X X . . . .
. X . . # # . . . .
X . . B # # B . X X
X . . X X # # . P X
. . . . # # . . . .
. . . . X P X . . .
```

`R` = robot, `B` = butter, `X` = obstacle, `P` = target, `#` = cost-2 cell, `.` = cost-1 cell.

### 1.6 Output Format

The output file contains three lines:

1. The sequence of actions, separated by spaces, using `U`, `D`, `L`, `R`.
2. The total cost of the path.
3. The depth of the goal state (the number of actions in the path).

**Example output:**

```
R R U U L R D
12
7
```

If no solution exists, the output file must contain only:

```
can't pass the butter
```

### 1.7 Implementation Requirements

The project is implemented in three phases:

| Phase | Work |
|-------|------|
| **1** | The `Successor` function and the classes and helpers needed by the search algorithms |
| **2** | Uninformed search: **BFS**, **DFS**, **IDS**, **UCS** |
| **3** | A **heuristic function**, then informed search: **A\*** and **Best-First Search** |

All algorithms must be implemented from scratch, without ready-made search libraries.