# 19. Remove Nth Node From End of List

**Difficulty:** Medium · **Pattern:** Linked List · **LeetCode:** 19

> Step through this solution one move at a time: **[Remove Nth Node From End of List, visual walkthrough](https://tweakcode.app/solutions/remove-nth-node-from-end-of-list)**

## The problem in plain words

Remove the `n`th node from the end of a linked list and return the head. `n = 1` is the last node. The list may become empty.

Removing the 3rd node from the end of `[10, 20, 30, 40]` (counting 40, 30, 20) gives `[10, 30, 40]`.

## The key idea

To unlink a node you need the node just before it. Counting the length first and then walking `length - n` steps works, but takes two passes.

One pass is enough with two pointers `n` nodes apart. Start both at a dummy node placed before the head, move `lead` `n` steps ahead, then move both until `lead` is on the last node. `trail` is then just before the node to remove. The dummy means removing the head needs no special case.

## Solution: Two Pointers n Apart

1. `dummy = ListNode(0, head)`; `lead = trail = dummy`.
2. Move `lead` forward `n` times.
3. While `lead.next` exists, move both.
4. Set `trail.next = trail.next.next` and return `dummy.next`.

```python
class Solution:
    def removeNthFromEnd(self, head: Optional[ListNode], n: int) -> Optional[ListNode]:
        dummy = ListNode(0, head)
        lead = trail = dummy
        for _ in range(n):
            lead = lead.next
        while lead.next:
            lead = lead.next
            trail = trail.next
        trail.next = trail.next.next
        return dummy.next
```

**Time:** O(L) · **Space:** O(1)

## Common mistakes

- **Removing the head** When `n` equals the length, the head itself goes. Without a dummy you'd need a special case; with it, `trail` simply stays at the dummy.
- **Off-by-one gap** Move `lead` exactly `n` steps from the dummy and stop when `lead.next` is `None`. Then `trail` is the node before the target, not the target itself.
- **Returning `head` instead of `dummy.next`** If the head was removed, the old `head` is no longer in the list.

## How to recognize this pattern

- Something about the `k`th node from the end of a list.
- Two pointers with a fixed gap turn "from the end" into "from the front" without knowing the length.
- Any edit that might remove or replace the head: add a dummy node.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/remove-nth-node-from-end-of-list) has the slower approaches too (Count the Length First), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
