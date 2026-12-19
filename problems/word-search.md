# 79. Word Search

**Difficulty:** Medium · **Pattern:** Backtracking · **LeetCode:** 79

> Step through this solution one move at a time: **[Word Search, visual walkthrough](https://tweakcode.app/solutions/word-search)**

## The problem in plain words

Return `true` if `word` can be spelled by a path through the letter grid `board`, stepping up, down, left or right between cells and never using a cell twice. Otherwise return `false`.

In `[["S","T","O"],["E","A","R"],["N","D","K"]]`, `"STAR"` is there (right, down, right), but `"TAT"` is not, because it would reuse the T.

## The key idea

Any cell holding the first letter could start the word, and from each cell there are up to four ways to continue. That is a search tree, and backtracking explores it: try a step, recurse, and undo the step if it leads nowhere.

Two things keep it correct and fast. Stop a branch the moment a cell doesn't match the next letter. And mark the cells on the current path (here by overwriting them with `#`) so the path can't reuse them, then restore them on the way back.

## Solution: Backtracking, Marking the Board In Place

1. For each cell, start `dfs(r, c, 0)`.
2. Fail on out of bounds or a mismatched letter; succeed when `i == len(word)`.
3. Overwrite the cell with `#`, try the four neighbors, then put the letter back.

```python
class Solution:
    def exist(self, board: List[List[str]], word: str) -> bool:
        rows, cols = len(board), len(board[0])
        def dfs(r, c, i):
            if i == len(word):
                return True
            if not (0 <= r < rows and 0 <= c < cols) or board[r][c] != word[i]:
                return False
            board[r][c] = "#"
            found = (dfs(r + 1, c, i + 1) or dfs(r - 1, c, i + 1)
                     or dfs(r, c + 1, i + 1) or dfs(r, c - 1, i + 1))
            board[r][c] = word[i]
            return found
        return any(dfs(r, c, 0) for r in range(rows) for c in range(cols))
```

**Time:** O(m·n·3ᴸ) · **Space:** O(L)

## Common mistakes

- **Forgetting to restore the cell** If a branch fails and the `#` stays, later paths can't use that cell. Always put the letter back before returning, even on success paths you might reuse.
- **Checking the length before the bounds** Test `i == len(word)` first. A word can finish on the grid's edge, and the next call steps out of bounds with nothing left to match.
- **Reusing a cell** `"TAT"` must be false on the example board. Without marking the path, the search walks T → A → T on the same T.

## How to recognize this pattern

- Find whether a path through a grid or graph spells or sums to something, using each cell at most once.
- "Return all" or "does any exist" over choices that branch at every step: backtracking with pruning.
- Many words on the same board at once is Word Search II, which adds a trie.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/word-search) has the slower approaches too (Backtracking With a Visited Set), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
