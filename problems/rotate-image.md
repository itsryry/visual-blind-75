# 48. Rotate Image

**Difficulty:** Medium · **Pattern:** Matrix · **LeetCode:** 48

> Step through this solution one move at a time: **[Rotate Image, visual walkthrough](https://tweakcode.app/solutions/rotate-image)**

## The problem in plain words

Turn an `n × n` grid a quarter turn clockwise, changing the grid itself rather than building a new one.

After the turn, the left column read from bottom to top becomes the top row. So `[[2, 7, 4], [9, 1, 6], [3, 8, 5]]` becomes `[[3, 9, 2], [8, 1, 7], [5, 6, 4]]`.

## The key idea

A clockwise turn moves the value at `(r, c)` to `(c, n - 1 - r)`. Writing that directly with a copy is easy; doing it in place means each value you write overwrites one you still need.

Split the move in two. Transposing, swapping `(r, c)` with `(c, r)`, turns rows into columns. Reversing each row then maps column `c` to `n - 1 - c`. Together: `(r, c) → (c, r) → (c, n - 1 - r)`, which is exactly the rotation. Both steps are plain swaps, so nothing gets overwritten.

## Solution: Transpose, Then Reverse Each Row

1. For each `i`, and each `j` from `i + 1` to `n - 1`, swap `matrix[i][j]` and `matrix[j][i]`.
2. Reverse each row.
3. Return `matrix`.

```python
class Solution:
    def rotate(self, matrix: List[List[int]]) -> List[List[int]]:
        n = len(matrix)
        for i in range(n):
            for j in range(i + 1, n):
                matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
        for row in matrix:
            row.reverse()
        return matrix
```

**Time:** O(n²) · **Space:** O(1)

## Common mistakes

- **Transposing twice** If the inner loop starts at `j = 0`, every pair is swapped twice and the grid ends up unchanged. Start at `j = i + 1`.
- **Reversing the wrong way** Transpose plus reversing rows is clockwise. Transpose plus reversing columns is counterclockwise. Check one corner on the example before you code: the bottom-left value must end top-left.
- **Replacing the grid instead of editing it** In Python, `matrix = rotated` only rebinds the local name; the caller's grid doesn't change. Use `matrix[:] = rotated` or edit in place.

## How to recognize this pattern

- A grid must be rotated, flipped or mirrored in place.
- A hard transformation can often be written as two simple ones: a transpose and a reflection, or two reversals.
- Square input with an in-place requirement usually means swaps across the diagonal or around the layers.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/rotate-image) has the slower approaches too (Copy Into a New Grid), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
