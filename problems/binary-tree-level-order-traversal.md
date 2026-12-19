# 102. Binary Tree Level Order Traversal

**Difficulty:** Medium · **Pattern:** Trees · **LeetCode:** 102

> Step through this solution one move at a time: **[Binary Tree Level Order Traversal, visual walkthrough](https://tweakcode.app/solutions/binary-tree-level-order-traversal)**

## The problem in plain words

Return the tree's values level by level: a list per depth, starting from the root, each list ordered left to right. An empty tree gives `[]`.

## The key idea

Visiting nodes in order of distance from the root is breadth-first search with a queue.

To know where one level ends and the next begins, snapshot the queue's size at the start of each round: exactly that many nodes belong to the current level. Their children, appended during the round, form the next level.

## Solution: Breadth-First with a Queue

1. If the tree is empty, return `[]`.
2. Put the root in a queue. While it's not empty: `size = len(queue)`.
3. Pop `size` nodes, append each value to `level`, and enqueue its left then right child.
4. Append `level` to the result.

```python
from collections import deque


class Solution:
    def levelOrder(self, root: Optional[TreeNode]) -> list[list[int]]:
        if root is None:
            return []
        result = []
        queue = deque([root])
        while queue:
            level = []
            for _ in range(len(queue)):
                node = queue.popleft()
                level.append(node.val)
                if node.left:
                    queue.append(node.left)
                if node.right:
                    queue.append(node.right)
            result.append(level)
        return result
```

**Time:** O(n) · **Space:** O(w) for the queue, for the widest level w

## Common mistakes

- **Reading the queue size inside the loop** The queue grows as children are added. Take the size once, before popping.
- **Using a list's pop(0)** In Python, `list.pop(0)` is O(n). Use `collections.deque`.
- **Returning [[]] for an empty tree** No nodes means no levels: return `[]`.

## How to recognize this pattern

- "Level by level", "by depth", "nearest first": BFS with a queue.
- Variants (zigzag, right side view, level averages) are this loop with one line changed.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/binary-tree-level-order-traversal) has the slower approaches too (Depth-First with a Depth Index), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
