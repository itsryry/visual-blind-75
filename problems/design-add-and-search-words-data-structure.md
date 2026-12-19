# 211. Design Add and Search Words

**Difficulty:** Medium · **Pattern:** Tries · **LeetCode:** 211

> Step through this solution one move at a time: **[Design Add and Search Words, visual walkthrough](https://tweakcode.app/solutions/design-add-and-search-words-data-structure)**

## The problem in plain words

Design a `WordDictionary` with two operations. `addWord(word)` stores a lowercase word. `search(word)` returns `true` if any stored word matches the pattern: same length, every letter equal, and each `.` matching exactly one letter of any kind.

After adding `pin`, `pan` and `spin`, `search("p.n")` is true, `search("pe.")` is false and `search("....")` is true.

## The key idea

Words that share a prefix should share work. A trie stores each word as a path of letters from the root, so a search follows one letter per level and stops as soon as the next letter is missing.

A `.` doesn't name one child; it allows all of them. So search becomes a depth-first search: on a letter, follow that one child; on a dot, try every child and succeed if any branch does. At the end of the pattern, the node must mark the end of a stored word.

## Solution: Trie With DFS on Dots

1. `addWord` walks or creates one child per letter and marks the last node.
2. `search` calls `dfs(root, 0)`.
3. In `dfs`, return the end mark at the end of the pattern; branch over all children on `.`; otherwise follow the one matching child.

```python
class WordDictionary:
    def __init__(self):
        self.root = {}

    def addWord(self, word: str) -> None:
        node = self.root
        for ch in word:
            node = node.setdefault(ch, {})
        node["$"] = True

    def search(self, word: str) -> bool:
        def dfs(node, i):
            if i == len(word):
                return "$" in node
            if word[i] == ".":
                return any(dfs(child, i + 1) for key, child in node.items() if key != "$")
            child = node.get(word[i])
            return child is not None and dfs(child, i + 1)
        return dfs(self.root, 0)
```

**Time:** O(L) · **Space:** O(n·L)

## Common mistakes

- **Matching prefixes as words** Reaching the end of the pattern isn't enough: the node must mark the end of a stored word. Otherwise `"pi"` would match after adding `pin`.
- **Treating the end marker as a child** If the marker lives in the same map as the letters (like `"$"` here), skip it when branching on a dot.
- **Returning on the first dot branch** A dot must try every child. Return `true` as soon as one succeeds, but only return `false` after all of them fail.

## How to recognize this pattern

- Many words share prefixes, and queries walk them letter by letter.
- Wildcards that match one character turn a trie lookup into a DFS over children.
- Design questions with insert and search operations on strings, like autocomplete or spell check.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/design-add-and-search-words-data-structure) has the slower approaches too (Compare Against Every Word), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
