# 235. Lowest Common Ancestor of a BST

**Difficulty:** Medium · **Pattern:** Trees · **LeetCode:** 235

> Step through this solution one move at a time: **[Lowest Common Ancestor of a BST, visual walkthrough](https://tweakcode.app/solutions/lowest-common-ancestor-of-a-binary-search-tree)**

## The problem in plain words

Given two different nodes `p` and `q` in a binary search tree, return their lowest common ancestor: the deepest node that has both of them in its subtree. A node counts as part of its own subtree, so if `p` is above `q`, the answer is `p`.

In the tree `[20, 10, 30, 5, 15, 25, 35, null, null, 12, 18]`, the answer for 12 and 35 is the root, 20, and for 12 and 10 it is 10.

## The key idea

Start at the root and ask where `p` and `q` are. If both values are smaller than the current node, both are in its left subtree, so the answer is down there too. If both are larger, go right.

Otherwise they split here: one goes left and one goes right, or one of them is the current node. Either way the current node is the deepest one that contains both. The BST ordering means you never need to search both sides.

## Solution: Walk Down Using the BST Order

1. Set `node = root`.
2. If `p.val` and `q.val` are both less than `node.val`, go left; if both are greater, go right.
3. Otherwise return `node`.

```python
class Solution:
    def lowestCommonAncestor(self, root: TreeNode, p: TreeNode, q: TreeNode) -> TreeNode:
        node = root
        while node:
            if p.val < node.val and q.val < node.val:
                node = node.left
            elif p.val > node.val and q.val > node.val:
                node = node.right
            else:
                return node
        return None
```

**Time:** O(h) · **Space:** O(1)

## Common mistakes

- **Forgetting a node is its own ancestor** If `p` is 10 and `q` is 12 inside 10's subtree, the answer is 10. The `else` branch handles it: at node 10, the values don't both go one way.
- **Using the general-tree answer by default** It works, but interviewers asking the BST version expect you to use the ordering. Mention both and explain why the BST one is faster.
- **Comparing nodes instead of values** Ordering checks need `p.val` and `node.val`. Comparing node objects directly fails or compares identity.

## How to recognize this pattern

- A BST question where the answer lies on the path from the root, such as an ancestor, a floor or ceiling, or a search.
- If both targets fall on the same side of a node, you can discard the other side entirely.
- Without the BST property (a general binary tree), switch to the recursive search that checks both sides.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/lowest-common-ancestor-of-a-binary-search-tree) has the slower approaches too (General Binary Tree Search), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
