# 323. Number of Connected Components

**Difficulty:** Medium · **Pattern:** Graphs · **LeetCode:** 323

> Step through this solution one move at a time: **[Number of Connected Components, visual walkthrough](https://tweakcode.app/solutions/number-of-connected-components-in-an-undirected-graph)**

## The problem in plain words

A graph has `n` nodes numbered `0` to `n - 1`, and `edges` lists undirected connections. Return how many separate connected pieces it has. A node with no edges is a piece on its own.

For `n = 6` and `[[0, 3], [1, 4], [3, 5]]`, the pieces are {0, 3, 5}, {1, 4} and {2}, so the answer is 3.

## The key idea

Start by counting every node as its own piece: `n` pieces. Each edge either joins two different pieces, which lowers the count by one, or connects two nodes already in the same piece, which changes nothing.

Union-find answers "are these in the same piece?" quickly. Every node points to a parent; following parents leads to the piece's root. Two nodes share a piece exactly when they share a root, and merging pieces is one pointer change.

## Solution: Union-Find

1. Set `parent = list(range(n))` and `count = n`.
2. For each edge, find both roots; if they differ, merge them and do `count -= 1`.
3. Return `count`.

```python
class Solution:
    def countComponents(self, n: int, edges: List[List[int]]) -> int:
        parent = list(range(n))
        def find(x):
            while parent[x] != x:
                parent[x] = parent[parent[x]]
                x = parent[x]
            return x
        count = n
        for a, b in edges:
            ra, rb = find(a), find(b)
            if ra != rb:
                parent[ra] = rb
                count -= 1
        return count
```

**Time:** O(n + e·α(n)) · **Space:** O(n)

## Common mistakes

- **Forgetting isolated nodes** Nodes that appear in no edge are pieces too. Counting from `n` down handles them; counting pieces seen in `edges` misses them.
- **Merging nodes instead of roots** `parent[a] = b` can break a piece apart if `a` isn't a root. Always link the roots: `parent[find(a)] = find(b)`.
- **Deep recursion** A recursive DFS or `find` on a long chain can hit Python's recursion limit. Use an explicit stack or the iterative `find` shown here.

## How to recognize this pattern

- Count groups, islands of connections, or friend circles from a list of pairwise links.
- Edges arrive one at a time and you need to know whether two items are already connected.
- The same union-find also detects cycles (Graph Valid Tree, Redundant Connection).

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/number-of-connected-components-in-an-undirected-graph) has the slower approaches too (DFS From Every Unvisited Node), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
