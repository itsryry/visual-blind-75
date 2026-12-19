# 212. Word Search II

**Difficulty:** Hard · **Pattern:** Tries · **LeetCode:** 212

> Step through this solution one move at a time: **[Word Search II, visual walkthrough](https://tweakcode.app/solutions/word-search-ii)**

## The problem in plain words

Return every word from `words` that can be traced on the letter grid `board`, stepping up, down, left or right and never reusing a cell within one word. Return them in sorted order.

On `[["c","a","t"],["r","o","d"],["e","n","s"]]` with `["acre", "cat", "cod", "nod", "ton"]`, the answer is `["acre", "cat", "nod"]`.

## The key idea

Running Word Search once per word repeats the same grid walks over and over: `cat` and `cod` both start by finding a `c`. Put all the words in a trie instead, and walk the grid once per starting cell, following the trie as you go.

A path dies the moment its letters stop being a prefix of any word. When the walk reaches a trie node that ends a word, record the word. Removing it from the trie stops it from being found twice.

## Solution: Trie + One DFS per Cell

1. Insert every word into a trie; mark each word's end with the word itself.
2. For each cell, call `dfs(r, c, root)`.
3. In `dfs`, stop if the letter has no child; collect and remove a word if the child ends one; mark the cell, visit four neighbors, restore it.
4. Return the found words sorted.

```python
class Solution:
    def findWords(self, board: List[List[str]], words: List[str]) -> List[str]:
        root = {}
        for word in words:
            node = root
            for ch in word:
                node = node.setdefault(ch, {})
            node["$"] = word
        rows, cols = len(board), len(board[0])
        found = []

        def dfs(r, c, node):
            ch = board[r][c]
            if ch not in node:
                return
            nxt = node[ch]
            if "$" in nxt:
                found.append(nxt.pop("$"))
            board[r][c] = "#"
            for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols:
                    dfs(nr, nc, nxt)
            board[r][c] = ch

        for r in range(rows):
            for c in range(cols):
                dfs(r, c, root)
        return sorted(found)
```

**Time:** O(m·n·3ᴸ) · **Space:** O(w·L)

## Common mistakes

- **Reporting a word twice** A word can be traced along several paths. Remove it from the trie (or clear its end marker) when it's found.
- **Restarting the trie on each step** The DFS must carry the current trie node down with it. Looking each partial path up from the root again throws away the point of the trie.
- **Not restoring the board** The board is shared by every starting cell. Put each letter back after exploring from it.

## How to recognize this pattern

- Search for many words or patterns at once in the same text or grid.
- Word Search with a list of words instead of one word.
- Branches should stop as soon as the current prefix matches nothing: a trie gives that check in `O(1)`.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/word-search-ii) has the slower approaches too (Run Word Search for Each Word), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
