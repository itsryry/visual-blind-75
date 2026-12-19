# 73. Set Matrix Zeroes

**Difficulty:** Medium · **Pattern:** Matrix · **LeetCode:** 73

> Step through this solution one move at a time: **[Set Matrix Zeroes, visual walkthrough](https://tweakcode.app/solutions/set-matrix-zeroes)**

## The problem in plain words

For every cell that starts out as 0, set its entire row and entire column to 0. Change the grid in place.

Only the original zeros spread. A cell you turn into 0 along the way must not clear its own row and column too.

## The key idea

You can't clear rows as you find zeros, because the zeros you write would look like original ones later. So do it in two passes: first record which rows and columns to clear, then clear them.

The record can be two sets, which costs `O(m + n)` memory. To get `O(1)`, store the record inside the grid itself: row 0 notes which columns to clear and column 0 notes which rows to clear. Row 0 and column 0 need their own answer too, so save two booleans before using them as notepads.

## Solution: Use the First Row and Column as Markers

1. Save `first_row_zero` and `first_col_zero`.
2. For every inner cell `(r, c)` with `r, c ≥ 1` that is 0, set `matrix[r][0]` and `matrix[0][c]` to 0.
3. For every inner cell, set it to 0 if `matrix[r][0]` or `matrix[0][c]` is 0.
4. Finally clear row 0 if `first_row_zero`, and column 0 if `first_col_zero`.

```python
class Solution:
    def setZeroes(self, matrix: List[List[int]]) -> List[List[int]]:
        rows, cols = len(matrix), len(matrix[0])
        first_row_zero = 0 in matrix[0]
        first_col_zero = any(matrix[r][0] == 0 for r in range(rows))
        for r in range(1, rows):
            for c in range(1, cols):
                if matrix[r][c] == 0:
                    matrix[r][0] = 0
                    matrix[0][c] = 0
        for r in range(1, rows):
            for c in range(1, cols):
                if matrix[r][0] == 0 or matrix[0][c] == 0:
                    matrix[r][c] = 0
        if first_row_zero:
            for c in range(cols):
                matrix[0][c] = 0
        if first_col_zero:
            for r in range(rows):
                matrix[r][0] = 0
        return matrix
```

**Time:** O(m·n) · **Space:** O(1)

## Common mistakes

- **Clearing as you go** Zeroing a row the moment you find a 0 creates new zeros that later look original, and the whole grid can end up cleared. Record first, clear second.
- **Clearing row 0 or column 0 too early** Row 0 and column 0 hold the notes. If you clear them before the inner cells are processed, every column or row looks marked. Process them last.
- **Sharing one flag for `matrix[0][0]`** The corner cell belongs to both row 0 and column 0, so it can't say which one had the zero. That's why the first row and first column each get their own boolean.

## How to recognize this pattern

- A change must spread across rows or columns, but only from the original values, not from ones you just wrote.
- The follow-up asks for `O(1)` space on a grid you're allowed to modify: the grid itself can hold your bookkeeping.
- Two-pass "mark, then apply" is the same idea as Game of Life's in-place update.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/set-matrix-zeroes) has the slower approaches too (Remember Rows and Columns in Sets), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
