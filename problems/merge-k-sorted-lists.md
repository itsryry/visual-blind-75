# 23. Merge k Sorted Lists

**Difficulty:** Hard · **Pattern:** Linked List · **LeetCode:** 23

> Step through this solution one move at a time: **[Merge k Sorted Lists, visual walkthrough](https://tweakcode.app/solutions/merge-k-sorted-lists)**

## The problem in plain words

You get `k` linked lists, each sorted in ascending order. Merge them into one sorted linked list and return its head. The array may be empty, and so may any list in it.

For `[[2, 7, 9], [-1, 5], [3, 3, 10]]` the answer is `[-1, 2, 3, 3, 5, 7, 9, 10]`.

## The key idea

The next node of the merged list is always the smallest of the `k` current heads. Nothing deeper in any list can be smaller than its own head.

Scanning all `k` heads each time costs `O(k)` per node. A min-heap keeps the heads ordered, so taking the smallest and adding its successor both cost `O(log k)`. With `N` nodes in total, that's `O(N log k)`.

## Solution: Min-Heap of List Heads

1. Push `(head.val, i, head)` for each non-empty list.
2. While the heap is not empty, pop the smallest node and link it after `tail`.
3. If that node has a `next`, push it.
4. Return the node after the dummy head.

```python
import heapq

class Solution:
    def mergeKLists(self, lists: List[Optional[ListNode]]) -> Optional[ListNode]:
        heap = [(node.val, i, node) for i, node in enumerate(lists) if node]
        heapq.heapify(heap)
        dummy = tail = ListNode()
        while heap:
            _, i, node = heapq.heappop(heap)
            tail.next = node
            tail = node
            if node.next:
                heapq.heappush(heap, (node.next.val, i, node.next))
        return dummy.next
```

**Time:** O(N log k) · **Space:** O(k)

## Common mistakes

- **Comparing nodes on ties in Python** `heapq` compares tuples item by item. If two values tie and the tuple is `(val, node)`, Python tries to compare the nodes and raises a `TypeError`. Put a unique index in the middle.
- **Merging one list at a time** Merging list 1 into list 2, then the result into list 3, and so on, rereads the growing result each time: `O(N·k)`. Pair the lists up, or use a heap.
- **Forgetting empty lists** Only push heads that exist. `lists` can be `[]`, or contain `None`/`null` entries.

## How to recognize this pattern

- You need the smallest (or largest) item among `k` sorted sources, over and over.
- Phrases like "merge k sorted", "k-way merge" or "smallest range covering k lists".
- The heap only needs to hold one candidate per source at a time.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/merge-k-sorted-lists) has the slower approaches too (Collect and Sort), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
