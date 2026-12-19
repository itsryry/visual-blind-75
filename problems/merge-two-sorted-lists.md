# 21. Merge Two Sorted Lists

**Difficulty:** Easy · **Pattern:** Linked List · **LeetCode:** 21

> Step through this solution one move at a time: **[Merge Two Sorted Lists, visual walkthrough](https://tweakcode.app/solutions/merge-two-sorted-lists)**

## The problem in plain words

Two linked lists are each sorted ascending. Splice their nodes together into one sorted list and return its head.

## The key idea

The smallest remaining value is always at the front of one of the two lists. Take it, attach it to the result, and repeat. That's the merge step of merge sort.

A dummy node in front of the result removes the special case for the very first node: you always attach to `tail.next`, then return `dummy.next`.

## Solution: Iterative with a Dummy Head

1. Create `dummy` and set `tail = dummy`.
2. While both lists have nodes: attach the smaller front node to `tail.next`, advance that list, advance `tail`.
3. Attach whichever list is left. Return `dummy.next`.

```python
class Solution:
    def mergeTwoLists(self, list1: Optional[ListNode], list2: Optional[ListNode]) -> Optional[ListNode]:
        dummy = tail = ListNode()
        while list1 and list2:
            if list1.val <= list2.val:
                tail.next, list1 = list1, list1.next
            else:
                tail.next, list2 = list2, list2.next
            tail = tail.next
        tail.next = list1 or list2
        return dummy.next
```

**Time:** O(n + m) · **Space:** O(1)

## Common mistakes

- **Forgetting the leftovers** When one list empties, the other may still have nodes. Attach them all at once; they're already sorted.
- **Special-casing the first node** Without a dummy head you need extra code to pick the starting node. The dummy makes every step the same.
- **Creating new nodes** Splice the existing nodes. Copying values into new nodes works but uses O(n + m) extra memory.

## How to recognize this pattern

- "Combine two sorted sequences": the merge step from merge sort.
- Building a new linked list node by node: start with a dummy head.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/merge-two-sorted-lists) has the slower approaches too (Recursion), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
