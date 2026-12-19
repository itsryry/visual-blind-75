# 143. Reorder List

**Difficulty:** Medium · **Pattern:** Linked List · **LeetCode:** 143

> Step through this solution one move at a time: **[Reorder List, visual walkthrough](https://tweakcode.app/solutions/reorder-list)**

## The problem in plain words

Rearrange a singly linked list `L0 → L1 → … → Ln` into `L0 → Ln → L1 → Ln-1 → L2 → …`, by relinking the existing nodes in place.

`[10, 20, 30, 40, 50, 60]` becomes `[10, 60, 20, 50, 30, 40]`.

## The key idea

The new order alternates between the front and the back of the list. Walking backwards isn't possible in a singly linked list, but you can make the back half walk forwards by reversing it.

So: find the middle with slow and fast pointers, cut the list there, reverse the second half, then weave the two halves together, taking one node from each in turn. Each step is a classic linked-list routine.

## Solution: Middle, Reverse, Weave

1. Move `slow` one step and `fast` two while `fast` can take two more.
2. Reverse the list starting at `slow.next`, then set `slow.next = None`.
3. Weave: `first.next = second`, `second.next = old first.next`, advance both.

```python
class Solution:
    def reorderList(self, head: Optional[ListNode]) -> None:
        slow = fast = head
        while fast.next and fast.next.next:
            slow = slow.next
            fast = fast.next.next
        prev, cur = None, slow.next
        slow.next = None
        while cur:
            cur.next, prev, cur = prev, cur, cur.next
        first, second = head, prev
        while second:
            first.next, first = second, first.next
            second.next, second = first, second.next
```

**Time:** O(n) · **Space:** O(1)

## Common mistakes

- **Not cutting the first half** Without `slow.next = None`, the first half still points into the reversed half and the result loops forever.
- **Losing `next` before relinking** Save `first.next` and `second.next` before overwriting them. Python's tuple assignment does this for you; other languages need temporaries.
- **Wrong middle for even lengths** With `fast.next and fast.next.next`, `slow` stops at the end of the first half, so the first half is never shorter than the second. Weaving stops when the reversed half runs out.

## How to recognize this pattern

- Interleave the front and back of a linked list, or check it against its own reverse (Palindrome Linked List).
- Hard linked-list rewrites are often three standard steps: find the middle, reverse a half, merge.
- An in-place requirement on a list rules out copying the values into an array.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/reorder-list) has the slower approaches too (Copy Nodes to an Array), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
