# 208. Implement Trie (Prefix Tree)

**Difficulty:** Medium · **Pattern:** Tries · **LeetCode:** 208

> Step through this solution one move at a time: **[Implement Trie (Prefix Tree), visual walkthrough](https://tweakcode.app/solutions/implement-trie-prefix-tree)**

## The problem in plain words

Build a `Trie` class for lowercase words with three methods: `insert(word)` stores a word, `search(word)` returns `true` only if that exact word was inserted, and `startsWith(prefix)` returns `true` if any stored word begins with `prefix`.

## The key idea

A trie stores words as paths of characters from a shared root. Words with a common prefix share the nodes for that prefix: `card` and `care` share `c → a → r`.

Each node maps a character to a child node and remembers whether a word ends there. Insert walks the path, creating missing nodes, and marks the last one. Search and startsWith walk the same path; search also needs the end mark.

Every operation costs time proportional to the word's length, regardless of how many words are stored.

## Solution: Trie of Character Nodes

1. `insert`: start at the root; for each character, create the child if missing and move to it; set `end = true` on the last node.
2. Shared helper `find(s)`: walk the characters and return the final node, or null if the path breaks.
3. `search(word)`: `find(word)` exists and has `end` set. `startsWith(prefix)`: `find(prefix)` exists.

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.end = False


class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for ch in word:
            node = node.children.setdefault(ch, TrieNode())
        node.end = True

    def _find(self, text: str):
        node = self.root
        for ch in text:
            node = node.children.get(ch)
            if node is None:
                return None
        return node

    def search(self, word: str) -> bool:
        node = self._find(word)
        return node is not None and node.end

    def startsWith(self, prefix: str) -> bool:
        return self._find(prefix) is not None
```

**Time:** O(L) per operation, for word length L · **Space:** O(total characters inserted)

## Common mistakes

- **Search returning true for a prefix** After inserting `apple`, `search("app")` must be `false`. That's what the `end` flag is for.
- **Marking end on the root** Set the flag on the node reached after the last character, not on the starting node.
- **Creating nodes during search** Lookups must not add nodes; use a read-only walk (`get`, not `setdefault`).

## How to recognize this pattern

- Many lookups by prefix (autocomplete, word games, dictionaries): a trie.
- "Search a grid for many words at once" is a trie plus DFS (Word Search II).

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/implement-trie-prefix-tree) has the slower approaches too (Sets of Words and Prefixes), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
