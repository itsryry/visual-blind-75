# 104. Maximum Depth of Binary Tree

**Difficulty:** Easy · **Pattern:** Trees · **LeetCode:** 104

> Step through this solution one move at a time: **[Maximum Depth of Binary Tree, visual walkthrough](https://tweakcode.app/solutions/maximum-depth-of-binary-tree)**

## The problem in plain words

Return the number of nodes on the longest path from the root down to a leaf. An empty tree has depth `0`; a single node has depth `1`.

## The key idea

The depth of a tree is one (for the root) plus the deeper of its two subtrees. An empty subtree has depth 0. That definition is already the algorithm.

If you'd rather avoid recursion, count levels with a breadth-first search: each pass over the queue is one more level.

## Solution: Recursive Depth-First

1. If `root` is null, return `0`.
2. Return `1 + max(maxDepth(root.left), maxDepth(root.right))`.

```python
class Solution:
    def maxDepth(self, root: Optional[TreeNode]) -> int:
        if root is None:
            return 0
        return 1 + max(self.maxDepth(root.left), self.maxDepth(root.right))
```

**Time:** O(n) · **Space:** O(h) call stack, for tree height h

## Common mistakes

- **Counting edges instead of nodes** This problem counts nodes, so a single node has depth 1, not 0.
- **Mixing up levels in BFS** Snapshot `len(queue)` before the inner loop; otherwise children added during the loop get counted in the same level.

## How to recognize this pattern

- A tree property defined in terms of the same property of the children: post-order recursion.
- "Per level" questions are BFS with a level-size snapshot.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/maximum-depth-of-binary-tree) has the slower approaches too (Breadth-First, Count Levels), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
