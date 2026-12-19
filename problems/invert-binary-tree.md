# 226. Invert Binary Tree

**Difficulty:** Easy · **Pattern:** Trees · **LeetCode:** 226

> Step through this solution one move at a time: **[Invert Binary Tree, visual walkthrough](https://tweakcode.app/solutions/invert-binary-tree)**

## The problem in plain words

Mirror a binary tree: every node's left and right children swap places, all the way down. Return the root.

## The key idea

Mirroring a tree is the same job at every node: swap its two children, then mirror each child's subtree. That self-similar shape is exactly what recursion is for.

The order doesn't matter: swap first and then recurse, or recurse first and then swap. Every node gets swapped exactly once.

## Solution: Recursive Depth-First

1. If `root` is null, return null.
2. Swap `root.left` and `root.right`.
3. Invert `root.left` and `root.right` recursively. Return `root`.

```python
class Solution:
    def invertTree(self, root: Optional[TreeNode]) -> Optional[TreeNode]:
        if root is None:
            return None
        root.left, root.right = root.right, root.left
        self.invertTree(root.left)
        self.invertTree(root.right)
        return root
```

**Time:** O(n) · **Space:** O(h) call stack, for tree height h

## Common mistakes

- **Swapping values instead of subtrees** Swapping only the children's values leaves their own subtrees in place. Swap the child pointers.
- **Overwriting before saving** In Java or C++, `root.left = root.right` loses the old left child unless you save it first (or use `swap`).

## How to recognize this pattern

- "Do the same thing at every node": recursive DFS on the tree.
- Mirror, flip, or compare-as-mirror problems are all small variations of this.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/invert-binary-tree) has the slower approaches too (Breadth-First with a Queue), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
