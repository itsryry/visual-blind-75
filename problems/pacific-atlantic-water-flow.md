# 417. Pacific Atlantic Water Flow

**Difficulty:** Medium · **Pattern:** Graphs · **LeetCode:** 417

> Step through this solution one move at a time: **[Pacific Atlantic Water Flow, visual walkthrough](https://tweakcode.app/solutions/pacific-atlantic-water-flow)**

## The problem in plain words

`heights` is a height map. The Pacific touches the top and left edges, the Atlantic the bottom and right edges. Water flows from a cell to a neighbor (up, down, left, right) of equal or lower height. Return every cell from which water can reach both oceans, sorted.

In `[[2, 3, 4], [1, 5, 3], [6, 2, 2]]` the answer is `[[0, 2], [1, 1], [2, 0]]`: the two corners touch both oceans, and the 5 in the middle flows up to the 3 on the Pacific edge and right to the 3 on the Atlantic edge.

## The key idea

Simulating water from every cell repeats the same downhill searches again and again. Turn it around: start from the oceans and walk uphill. Water can flow from cell A down to cell B exactly when you can climb from B to A.

Run one search from all Pacific edge cells at once, collecting every cell you can climb to. Do the same for the Atlantic. Each search visits every cell at most once, and the answer is the cells in both sets.

## Solution: Climb Uphill From Each Ocean

1. Pacific starts: the top row and the left column. Atlantic starts: the bottom row and the right column.
2. `climb` keeps a `seen` set and a stack, adding in-bounds, unseen neighbors that are at least as high.
3. Return the sorted intersection of the two sets.

```python
class Solution:
    def pacificAtlantic(self, heights: List[List[int]]) -> List[List[int]]:
        rows, cols = len(heights), len(heights[0])
        def climb(starts):
            seen = set(starts)
            stack = list(starts)
            while stack:
                r, c = stack.pop()
                for nr, nc in ((r + 1, c), (r - 1, c), (r, c + 1), (r, c - 1)):
                    if 0 <= nr < rows and 0 <= nc < cols and (nr, nc) not in seen:
                        if heights[nr][nc] >= heights[r][c]:
                            seen.add((nr, nc))
                            stack.append((nr, nc))
            return seen
        pacific = climb([(0, c) for c in range(cols)] + [(r, 0) for r in range(1, rows)])
        atlantic = climb([(rows - 1, c) for c in range(cols)] + [(r, cols - 1) for r in range(rows - 1)])
        return sorted([r, c] for r, c in pacific & atlantic)
```

**Time:** O(m·n) · **Space:** O(m·n)

## Common mistakes

- **Climbing in the wrong direction** From the ocean you move to neighbors that are equal or higher. Using "lower" here answers the wrong question.
- **Strict comparison** Water flows across equal heights, so the climb must allow equal neighbors: `>=`, not `>`.
- **Starting from one corner** Every edge cell drains into its ocean. Seed the search with the whole edge, not one cell.

## How to recognize this pattern

- "Which cells can reach the border" or "which cells can reach X": search backwards from X instead of forwards from every cell.
- Multi-source BFS/DFS: put every starting cell in the stack or queue at once.
- Two separate conditions on the same cell: compute a set for each and intersect.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/pacific-atlantic-water-flow) has the slower approaches too (Search Downhill From Every Cell), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
