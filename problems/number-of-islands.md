# 200. Number of Islands

**Difficulty:** Medium · **Pattern:** Graphs · **LeetCode:** 200

> Step through this solution one move at a time: **[Number of Islands, visual walkthrough](https://tweakcode.app/solutions/number-of-islands)**

## The problem in plain words

In a grid of `'1'` (land) and `'0'` (water), land cells that touch up, down, left or right form one island. Diagonal contact doesn't count. Return how many islands there are.

## The key idea

Scan the grid. The first time you step on an unvisited land cell, you've found a new island, so count it.

Then flood the whole island from there, marking every connected land cell as visited, so none of its other cells get counted again. The number of floods is the answer.

Each cell is visited a constant number of times, so the whole scan is linear in the grid size.

## Solution: Breadth-First Flood Fill

1. For each cell that is `'1'`: increment the count, mark it `'0'`, and push it on a queue.
2. While the queue has cells, pop one and push each land neighbour, marking it `'0'` when pushed.
3. Return the count.

```python
from collections import deque


class Solution:
    def numIslands(self, grid: list[list[str]]) -> int:
        rows, cols = len(grid), len(grid[0])
        count = 0
        for r in range(rows):
            for c in range(cols):
                if grid[r][c] != "1":
                    continue
                count += 1
                grid[r][c] = "0"
                queue = deque([(r, c)])
                while queue:
                    i, j = queue.popleft()
                    for ni, nj in ((i + 1, j), (i - 1, j), (i, j + 1), (i, j - 1)):
                        if 0 <= ni < rows and 0 <= nj < cols and grid[ni][nj] == "1":
                            grid[ni][nj] = "0"
                            queue.append((ni, nj))
        return count
```

**Time:** O(rows · cols) · **Space:** O(min(rows, cols)) for the queue in the worst case

## Common mistakes

- **Marking cells when popped instead of when pushed** In BFS, mark a cell as visited when you add it to the queue, or the same cell can be queued many times.
- **Counting diagonals** Only the four side neighbours join cells into one island.
- **Mutating input you need later** Sinking cells changes the grid. If the caller needs it intact, use a separate `visited` set.

## How to recognize this pattern

- Grids of connected regions (islands, rooms, provinces): flood fill with BFS or DFS.
- "How many groups?" on a graph is counting how many traversals you start.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/number-of-islands) has the slower approaches too (Depth-First Flood Fill), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
