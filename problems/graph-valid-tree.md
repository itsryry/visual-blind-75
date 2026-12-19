# 261. Graph Valid Tree

**Difficulty:** Medium · **Pattern:** Graphs · **LeetCode:** 261

> Step through this solution one move at a time: **[Graph Valid Tree, visual walkthrough](https://tweakcode.app/solutions/graph-valid-tree)**

## The problem in plain words

A graph has `n` nodes numbered `0` to `n - 1` and a list of undirected `edges`. Return `true` if the edges form a tree: every node can reach every other, and there are no cycles.

`n = 4, edges = [[0, 1], [1, 2], [1, 3]]` is a tree. `n = 4, edges = [[0, 1], [1, 2], [2, 0]]` is not: 0, 1 and 2 form a cycle and node 3 is cut off.

## The key idea

A tree on `n` nodes always has exactly `n - 1` edges. With fewer, something is disconnected; with more, there must be a cycle. So check the count first.

With exactly `n - 1` edges, the graph is a tree as long as no edge closes a cycle, because `n - 1` cycle-free edges must connect all `n` nodes. Union-find spots a cycle instantly: an edge whose two ends already share a root connects nodes that were already connected.

## Solution: Edge Count + Union-Find

1. Return `false` unless `len(edges) == n - 1`.
2. For each edge, find both roots; if equal, return `false`; otherwise merge.
3. Return `true`.

```python
class Solution:
    def validTree(self, n: int, edges: List[List[int]]) -> bool:
        if len(edges) != n - 1:
            return False
        parent = list(range(n))
        def find(x):
            while parent[x] != x:
                parent[x] = parent[parent[x]]
                x = parent[x]
            return x
        for a, b in edges:
            ra, rb = find(a), find(b)
            if ra == rb:
                return False
            parent[ra] = rb
        return True
```

**Time:** O(n·α(n)) · **Space:** O(n)

## Common mistakes

- **Checking only for cycles** `n = 4, edges = [[0, 1], [2, 3]]` has no cycle but isn't connected. The `n - 1` edge count (or a reachability check) catches it.
- **Checking only connectivity without the count** A connected graph with an extra edge has a cycle. Either check the count or detect cycles explicitly.
- **Treating undirected edges as a cycle** In a DFS that looks for cycles, the edge back to the node you came from is not a cycle. The count-first approach avoids that bookkeeping entirely.

## How to recognize this pattern

- Decide whether a set of undirected edges forms a tree, a forest, or contains a cycle.
- A tree on `n` nodes has `n - 1` edges: a quick first check for many graph questions.
- Union-find detects "these two were already connected" the moment an edge arrives.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/graph-valid-tree) has the slower approaches too (DFS: Connected and Acyclic), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
