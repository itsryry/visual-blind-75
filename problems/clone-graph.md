# 133. Clone Graph

**Difficulty:** Medium · **Pattern:** Graphs · **LeetCode:** 133

> Step through this solution one move at a time: **[Clone Graph, visual walkthrough](https://tweakcode.app/solutions/clone-graph)**

## The problem in plain words

Given a reference to one node of a connected undirected graph, return a deep copy of the whole graph: new node objects with the same values and the same connections, sharing nothing with the original.

Each node has a `val` and a list of `neighbors`. In TweakCode's editor version you get and return the graph as an adjacency list, like `[[2, 3], [1, 3], [1, 2, 4], [3]]`; the cloning logic is the same.

## The key idea

Copying a node means copying its neighbors, which means copying their neighbors, and so on. A plain recursive copy loops forever, because the graph has cycles: node 1 points to 2, and 2 points back to 1.

Keep a map from each original node to its copy. Before copying a node, check the map: if it's already there, reuse that copy. Put the copy in the map before visiting its neighbors, so a cycle back to it finds the copy instead of starting another.

## Solution: DFS With an Old-to-New Map

1. If the input is empty, return empty.
2. `copy(original)`: return `clones[original]` if present; else create the clone, store it, append `copy(neighbor)` for each neighbor, and return it.
3. Return `copy(node)`.

```python
class Solution:
    def cloneGraph(self, node: Optional["Node"]) -> Optional["Node"]:
        if node is None:
            return None
        clones = {}
        def copy(original):
            if original in clones:
                return clones[original]
            clone = Node(original.val)
            clones[original] = clone
            for neighbor in original.neighbors:
                clone.neighbors.append(copy(neighbor))
            return clone
        return copy(node)
```

**Time:** O(V + E) · **Space:** O(V)

## Common mistakes

- **Recursing without a map** Any cycle, including the two directions of a single undirected edge, makes a map-less copy recurse forever.
- **Storing the clone after its neighbors** If the clone goes into the map only after the loop over neighbors, a cycle back to this node creates a second copy. Store it first.
- **Returning the original nodes** A deep copy shares no nodes with the input. Appending `neighbor` instead of its clone links the copy back into the original graph.

## How to recognize this pattern

- Copy a structure with pointers that can form cycles or shared references: graphs, or a linked list with random pointers.
- You need to visit every node once and remember what you've already handled: a hash map from original to result.
- Any graph traversal (BFS or DFS) works once the visited check is in place.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/clone-graph) has the slower approaches too (BFS With an Old-to-New Map), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
