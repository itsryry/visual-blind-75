# 206. Reverse Linked List

**Difficulty:** Easy · **Pattern:** Linked List · **LeetCode:** 206

> Step through this solution one move at a time: **[Reverse Linked List, visual walkthrough](https://tweakcode.app/solutions/reverse-linked-list)**

## The problem in plain words

Reverse a singly linked list in place and return the new head. `1 → 2 → 3` becomes `3 → 2 → 1`. An empty list stays empty.

## The key idea

Each node points to the next one. Reversing means making each node point to the previous one instead.

Walk the list once with three references: `prev` (already reversed part), `curr` (the node being flipped) and `nxt` (saved so you don't lose the rest of the list when you overwrite `curr.next`). When `curr` runs off the end, `prev` is the new head.

## Solution: Iterative Three Pointers

1. Set `prev = None`, `curr = head`.
2. While `curr`: `nxt = curr.next`; `curr.next = prev`; `prev = curr`; `curr = nxt`.
3. Return `prev`.

```python
class Solution:
    def reverseList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        prev, curr = None, head
        while curr:
            nxt = curr.next
            curr.next = prev
            prev = curr
            curr = nxt
        return prev
```

**Time:** O(n) · **Space:** O(1)

## Common mistakes

- **Losing the rest of the list** Overwriting `curr.next` before saving it cuts the list off. Save `nxt` first.
- **Returning head** After the loop the old head is the tail. The new head is `prev`.
- **Leaving a cycle in the recursive version** Forgetting `head.next = None` leaves the last two nodes pointing at each other.

## How to recognize this pattern

- Any linked-list rearrangement (reverse a part, reorder, palindrome check) starts with this three-pointer move.
- "In place" on a linked list means rewiring `next` pointers, not copying values.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/reverse-linked-list) has the slower approaches too (Recursion), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
