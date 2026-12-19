# 295. Find Median from Data Stream

**Difficulty:** Hard · **Pattern:** Heap · **LeetCode:** 295

> Step through this solution one move at a time: **[Find Median from Data Stream, visual walkthrough](https://tweakcode.app/solutions/find-median-from-data-stream)**

## The problem in plain words

Design a `MedianFinder` that receives integers one at a time. `addNum(num)` stores a number, and `findMedian()` returns the median of everything stored so far: the middle value for an odd count, or the average of the two middle values for an even count.

Adding 7, 3, 4 and 20, with a median query after each, gives 7, 5.0, 4 and 5.5.

## The key idea

The median only depends on the middle of the sorted numbers. You don't need the rest in order, just quick access to the largest of the smaller half and the smallest of the larger half.

Keep two heaps: `low`, a max-heap with the smaller half, and `high`, a min-heap with the larger half. Keep their sizes equal, or `low` one bigger. Then the median is the top of `low`, or the average of both tops. Each insert needs a few heap moves to keep the halves ordered and balanced.

## Solution: Two Heaps

1. `addNum`: push into `low`; move `low`'s top to `high`; if `high` is larger, move its top back to `low`.
2. `findMedian`: if `low` is larger, return its top; else average the two tops.

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.low = []
        self.high = []

    def addNum(self, num: int) -> None:
        heapq.heappush(self.low, -num)
        heapq.heappush(self.high, -heapq.heappop(self.low))
        if len(self.high) > len(self.low):
            heapq.heappush(self.low, -heapq.heappop(self.high))

    def findMedian(self) -> float:
        if len(self.low) > len(self.high):
            return -self.low[0]
        return (-self.low[0] + self.high[0]) / 2
```

**Time:** O(log n) · **Space:** O(n)

## Common mistakes

- **Pushing straight into the smaller heap** Sizes stay balanced, but the halves can get out of order: a big number could end up in `low`. Route every new number through `low` and into `high` (or the other way) before balancing.
- **Integer division of the average** In Java and C++, `(a + b) / 2` truncates. Divide by `2.0`, and widen to `long` first to avoid overflow.
- **Forgetting Python's heaps are min-heaps** Store negatives in `low` and negate again when reading its top.

## How to recognize this pattern

- A running median, or any query about the middle of a growing collection.
- You need the largest of one group and the smallest of another, repeatedly: two heaps back to back.
- The follow-ups about bounded value ranges point at counting buckets instead of heaps.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/find-median-from-data-stream) has the slower approaches too (Keep a Sorted List), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
