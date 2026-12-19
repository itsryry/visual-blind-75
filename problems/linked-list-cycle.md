# 141. Linked List Cycle

**Difficulty:** Easy · **Pattern:** Linked List · **LeetCode:** 141

> Step through this solution one move at a time: **[Linked List Cycle, visual walkthrough](https://tweakcode.app/solutions/linked-list-cycle)**

## The problem in plain words

Return `true` if following `next` pointers from `head` eventually revisits a node (the list loops), and `false` if it reaches the end.

The follow-up asks for O(1) extra memory.

## The key idea

Remembering every visited node in a set works, but costs memory.

Instead, send two runners down the list: `slow` moves one node per step, `fast` moves two. If the list ends, `fast` hits the end first. If there's a loop, both end up circling inside it, and the gap between them shrinks by one each step, so `fast` must land on `slow`.

This is Floyd's cycle detection, also called the tortoise and hare.

## Solution: Fast and Slow Pointers

1. Set `slow = fast = head`.
2. While `fast` and `fast.next`: move `slow` one step and `fast` two steps.
3. If `slow is fast`, return `true`.
4. Return `false`.

```python
class Solution:
    def hasCycle(self, head: Optional[ListNode]) -> bool:
        slow = fast = head
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
            if slow is fast:
                return True
        return False
```

**Time:** O(n) · **Space:** O(1)

## Common mistakes

- **Comparing values instead of nodes** Two different nodes can hold the same value. Compare the node references (`is` in Python, `===` in JavaScript).
- **Checking before moving** Both pointers start at `head`, so checking `slow is fast` before the first move returns `true` immediately.
- **Null checks on fast** `fast.next.next` needs both `fast` and `fast.next` to exist. Check both in the loop condition.

## How to recognize this pattern

- "Does it loop?" with O(1) memory: fast and slow pointers.
- The same two pointers also find a list's middle node and where a cycle starts.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/linked-list-cycle) has the slower approaches too (Hash Set of Visited Nodes), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
