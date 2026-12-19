# 230. Kth Smallest Element in a BST

**Difficulty:** Medium · **Pattern:** Trees · **LeetCode:** 230

> Step through this solution one move at a time: **[Kth Smallest Element in a BST, visual walkthrough](https://tweakcode.app/solutions/kth-smallest-element-in-a-bst)**

## The problem in plain words

Return the `k`th smallest value in a binary search tree, counting from 1, so `k = 1` is the minimum.

For the tree `[9, 4, 15, 2, 7, 12, 20]` and `k = 4`, the values in order start `2, 4, 7, 9`, so the answer is 9.

## The key idea

In a BST, everything in a node's left subtree is smaller than the node, and everything in its right subtree is larger. So an inorder traversal (left, node, right) visits the values in ascending order.

The `k`th value the traversal visits is the answer. Doing the traversal with an explicit stack lets you stop the moment you reach it, instead of listing the whole tree.

## Solution: Iterative Inorder, Stop at k

1. Start with `node = root` and an empty stack.
2. Push nodes while going left; then pop one and decrement `k`.
3. If `k` is 0, return the popped value; otherwise set `node` to its right child.

```python
class Solution:
    def kthSmallest(self, root: Optional[TreeNode], k: int) -> int:
        stack = []
        node = root
        while stack or node:
            while node:
                stack.append(node)
                node = node.left
            node = stack.pop()
            k -= 1
            if k == 0:
                return node.val
            node = node.right
        return -1
```

**Time:** O(h + k) · **Space:** O(h)

## Common mistakes

- **Off by one on `k`** `k` counts from 1. Return when the counter reaches the `k`th visited node, or index `k - 1` in a list.
- **Sorting the values yourself** Collecting values in any order and sorting them ignores the BST property and costs `O(n log n)`. Inorder order is already sorted.
- **Recursion that can't stop early** A recursive inorder needs extra plumbing (a counter outside the function and a return flag) to stop at `k`. The stack version stops with a plain `return`.

## How to recognize this pattern

- A BST plus anything about order: the `k`th smallest, the next larger value, or a sorted listing.
- The follow-up about frequent inserts points at storing subtree sizes on each node.
- If you only need the first `k` items of a sorted traversal, use a traversal you can stop.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/kth-smallest-element-in-a-bst) has the slower approaches too (List Every Value, Then Index), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
