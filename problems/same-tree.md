# 100. Same Tree

**Difficulty:** Easy · **Pattern:** Trees · **LeetCode:** 100

> Step through this solution one move at a time: **[Same Tree, visual walkthrough](https://tweakcode.app/solutions/same-tree)**

## The problem in plain words

Return `true` if the binary trees `p` and `q` are identical: the same shape, with the same value at every position.

`[5, 3, 8, null, 4]` and `[5, 3, 8, null, 4]` are the same. `[7, 1, 9]` and `[7, 1, null, null, 9]` are not: the 9 sits in different places.

## The key idea

Two trees are the same exactly when their roots hold the same value, their left subtrees are the same, and their right subtrees are the same. That sentence is the whole algorithm, written as recursion.

The base cases handle shape: two empty trees match; one empty and one not don't. Comparing node by node also stops at the first difference.

## Solution: Recursive Comparison

1. Return `true` if both are `None`.
2. Return `false` if exactly one is `None` or the values differ.
3. Return `isSameTree(p.left, q.left) and isSameTree(p.right, q.right)`.

```python
class Solution:
    def isSameTree(self, p: Optional[TreeNode], q: Optional[TreeNode]) -> bool:
        if p is None and q is None:
            return True
        if p is None or q is None or p.val != q.val:
            return False
        return self.isSameTree(p.left, q.left) and self.isSameTree(p.right, q.right)
```

**Time:** O(n) · **Space:** O(h)

## Common mistakes

- **Comparing values but not shape** Trees with the same values in the same traversal order can still differ in shape. The `None` checks are what compare shape.
- **Reading `.val` before checking for `None`** Check whether either node is missing before touching `p.val` or `q.val`.
- **Comparing node objects** `p == q` compares identity, not contents. Two separate trees with equal values are never the same object.

## How to recognize this pattern

- Compare two trees, or a tree with itself (Symmetric Tree), position by position.
- A property defined as "the roots match and both subtrees match": write it as that recursion.
- Subtree of Another Tree reuses this check at every node of the bigger tree.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/same-tree) has the slower approaches too (Serialize Both and Compare), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
