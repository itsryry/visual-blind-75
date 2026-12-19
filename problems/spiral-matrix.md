# 54. Spiral Matrix

**Difficulty:** Medium · **Pattern:** Matrix · **LeetCode:** 54

> Step through this solution one move at a time: **[Spiral Matrix, visual walkthrough](https://tweakcode.app/solutions/spiral-matrix)**

## The problem in plain words

Return every value of an `m × n` grid in clockwise spiral order: across the top row, down the right column, back along the bottom row, up the left column, then the same again on the smaller grid inside.

For `[[3, 1, 4], [1, 5, 9], [2, 6, 5]]` the answer is `[3, 1, 4, 9, 5, 6, 2, 1, 5]`.

## The key idea

Keep four boundaries around the part of the grid you haven't visited: `top`, `bottom`, `left` and `right`. Walking a side uses up that row or column, so move its boundary one step inward.

The only tricky part is the end. When one row or one column is left, the walk across the top and the walk back along the bottom would cover the same cells. Re-check `top <= bottom` before walking the bottom row and `left <= right` before walking the left column.

## Solution: Shrinking Boundaries

1. Set `top = 0`, `bottom = m - 1`, `left = 0`, `right = n - 1`.
2. While `top <= bottom` and `left <= right`: walk the top row left to right and do `top += 1`; walk the right column top to bottom and do `right -= 1`.
3. If `top <= bottom`, walk the bottom row right to left and do `bottom -= 1`. If `left <= right`, walk the left column bottom to top and do `left += 1`.

```python
class Solution:
    def spiralOrder(self, matrix: List[List[int]]) -> List[int]:
        result = []
        top, bottom = 0, len(matrix) - 1
        left, right = 0, len(matrix[0]) - 1
        while top <= bottom and left <= right:
            for c in range(left, right + 1):
                result.append(matrix[top][c])
            top += 1
            for r in range(top, bottom + 1):
                result.append(matrix[r][right])
            right -= 1
            if top <= bottom:
                for c in range(right, left - 1, -1):
                    result.append(matrix[bottom][c])
                bottom -= 1
            if left <= right:
                for r in range(bottom, top - 1, -1):
                    result.append(matrix[r][left])
                left += 1
        return result
```

**Time:** O(m·n) · **Space:** O(1)

## Common mistakes

- **Repeating the last row or column** Without the `top <= bottom` and `left <= right` checks inside the loop, a grid that isn't square walks its final row or column twice. Test a `1 × 4` and a `4 × 1` grid.
- **Off-by-one boundaries** Treat all four boundaries as inclusive and move each one right after its side is walked. Mixing inclusive and exclusive bounds is the usual source of skipped corners.
- **Assuming the grid is square** Spiral Matrix allows `m ≠ n`. Rotate Image is the square one. Use `len(matrix[0])` for the width.

## How to recognize this pattern

- You need to visit a grid layer by layer, from the outside in, or fill one in spiral order (Spiral Matrix II).
- Four shrinking boundaries are a clean way to describe "the part not done yet" in any rectangular walk.
- If you find yourself adding a visited grid to a walk with a fixed shape, boundaries can usually replace it.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/spiral-matrix) has the slower approaches too (Simulate With a Direction and a Visited Grid), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
