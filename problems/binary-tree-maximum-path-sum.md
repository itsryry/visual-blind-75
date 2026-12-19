# 124. Binary Tree Maximum Path Sum

**Difficulty:** Hard · **Pattern:** Trees · **LeetCode:** 124

> Step through this solution one move at a time: **[Binary Tree Maximum Path Sum, visual walkthrough](https://tweakcode.app/solutions/binary-tree-maximum-path-sum)**

## The problem in plain words

A path is any sequence of connected nodes in a binary tree, with no node used twice. It doesn't have to pass through the root. Return the largest sum of node values along any path. Values can be negative, and a path has at least one node.

For `[4, -7, 5, null, null, 2, 6]` the answer is 15, from the path 4 → 5 → 6.

## The key idea

Every path has a highest node where it bends: it comes up from that node's left side (or not), goes through it, and continues down its right side (or not). So if you know, for each child, the best sum of a path going straight down from it, the best path bending at a node is `node.val + left + right`.

A post-order DFS computes those downward sums, called gains, bottom-up. Clip negative gains to 0, since you'd just not take that branch. Each node updates the global best with its bend, and returns `node.val + max(left, right)` to its parent, because a path continuing upward can only use one side.

## Solution: Post-Order DFS With Gains

1. Start `best` at negative infinity.
2. In `gain`, return 0 for an empty node; get `left` and `right` as `max(gain(child), 0)`.
3. Update `best` with `node.val + left + right` and return `node.val + max(left, right)`.
4. Call `gain(root)` and return `best`.

```python
class Solution:
    def maxPathSum(self, root: Optional[TreeNode]) -> int:
        best = float("-inf")
        def gain(node):
            nonlocal best
            if node is None:
                return 0
            left = max(gain(node.left), 0)
            right = max(gain(node.right), 0)
            best = max(best, node.val + left + right)
            return node.val + max(left, right)
        gain(root)
        return best
```

**Time:** O(n) · **Space:** O(h)

## Common mistakes

- **Returning the bend to the parent** A path going up to the parent can't use both children of this node. Return `node.val + max(left, right)`, not `node.val + left + right`.
- **Starting `best` at 0** If every value is negative, the answer is the largest single value, which is below 0. Start at negative infinity (or the root's value).
- **Not clipping negative gains** A child whose best downward path is negative should be skipped: `max(gain(child), 0)`.

## How to recognize this pattern

- A tree question where the answer can bend at any node, like diameter or longest path: return one thing upward and track the true answer separately.
- Post-order DFS when a node needs both children's results first.
- Negative values that you may choose to skip: clip contributions at 0.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/binary-tree-maximum-path-sum) has the slower approaches too (Best Path Through Every Node, Recomputed), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
