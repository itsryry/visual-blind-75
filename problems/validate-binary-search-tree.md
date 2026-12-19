# 98. Validate Binary Search Tree

**Difficulty:** Medium · **Pattern:** Trees · **LeetCode:** 98

> Step through this solution one move at a time: **[Validate Binary Search Tree, visual walkthrough](https://tweakcode.app/solutions/validate-binary-search-tree)**

## The problem in plain words

Return `true` if the tree is a valid binary search tree: for every node, everything in its left subtree is strictly smaller and everything in its right subtree is strictly larger.

The rule is about whole subtrees, not just direct children.

## The key idea

Checking `left.val < node.val < right.val` at each node isn't enough. In a tree with root 10, a node 15 deep in the left subtree can be larger than its own parent's left child rule allows and still break the root's rule.

Carry the allowed range down instead. The root may be anything. Going left tightens the upper bound to the current value; going right tightens the lower bound. Every node must sit strictly inside its range.

An equivalent view: an in-order traversal of a valid BST visits values in strictly increasing order.

## Solution: Recursive Range Check

1. If `node` is null, return `true`.
2. If `node.val <= low` or `node.val >= high`, return `false`.
3. Return `valid(node.left, low, node.val) and valid(node.right, node.val, high)`.

```python
class Solution:
    def isValidBST(self, root: Optional[TreeNode]) -> bool:
        def valid(node: Optional[TreeNode], low: float, high: float) -> bool:
            if node is None:
                return True
            if not (low < node.val < high):
                return False
            return valid(node.left, low, node.val) and valid(node.right, node.val, high)

        return valid(root, float("-inf"), float("inf"))
```

**Time:** O(n) · **Space:** O(h) call stack, for tree height h

## Common mistakes

- **Only comparing with direct children** A grandchild can violate an ancestor's bound while looking fine next to its parent. Pass bounds down.
- **Allowing equal values** The ordering is strict. A duplicate value anywhere makes the tree invalid.
- **Using INT_MIN/INT_MAX as bounds** In Java or C++, a node holding exactly `INT_MIN` or `INT_MAX` is then rejected. Use null bounds or a wider type.

## How to recognize this pattern

- "Is this a valid BST?": carry a (low, high) window down, or check in-order is increasing.
- Any rule that applies to a whole subtree needs information passed down from ancestors.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/validate-binary-search-tree) has the slower approaches too (In-Order Traversal), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
