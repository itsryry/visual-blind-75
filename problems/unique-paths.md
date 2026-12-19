# 62. Unique Paths

**Difficulty:** Medium · **Pattern:** 2D Dynamic Programming · **LeetCode:** 62

> Step through this solution one move at a time: **[Unique Paths, visual walkthrough](https://tweakcode.app/solutions/unique-paths)**

## The problem in plain words

A robot starts in the top-left cell of an `m × n` grid and can only move one cell down or one cell right. Return how many different routes reach the bottom-right cell.

For a 4 × 5 grid the answer is 35.

## The key idea

The last move into any cell comes either from the cell above or from the cell to the left. So the number of routes to a cell is the routes to the cell above plus the routes to the cell on its left.

Cells in the top row or left column have exactly one route: keep going right, or keep going down. Fill the grid from there, row by row, and the bottom-right cell holds the answer. Only the previous row is ever needed, so one row of memory is enough.

There's also a closed form: every route makes `m - 1` down moves and `n - 1` right moves, so the count is the number of ways to choose which moves go down, `C(m + n - 2, m - 1)`.

## Solution: One-Row DP

1. Start with `row = [1] * n`.
2. Repeat `m - 1` times: for `c` from 1, do `row[c] += row[c - 1]`.
3. Return `row[n - 1]`.

```python
class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        row = [1] * n
        for _ in range(m - 1):
            for c in range(1, n):
                row[c] += row[c - 1]
        return row[-1]
```

**Time:** O(m·n) · **Space:** O(n)

## Common mistakes

- **Forgetting the edges** The first row and first column are all 1, not 0. Starting the table at 0 everywhere gives 0 routes.
- **Recursion without memoization** The plain recursion recomputes each cell exponentially many times. Add a cache or switch to the table.
- **Overflow in the formula** Computing `(m + n - 2)!` directly overflows fast. Multiply and divide step by step, or use the DP.

## How to recognize this pattern

- Count the ways to reach a cell when each move only goes in a fixed set of directions, like right and down.
- Each cell's answer depends only on its neighbors above and to the left: fill a table in reading order.
- Variants add blocked cells (Unique Paths II) or costs (Minimum Path Sum) to the same recurrence.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/unique-paths) has the slower approaches too (Count Every Path Recursively, Grid DP), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
