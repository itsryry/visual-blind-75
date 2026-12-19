# 56. Merge Intervals

**Difficulty:** Medium · **Pattern:** Intervals · **LeetCode:** 56

> Step through this solution one move at a time: **[Merge Intervals, visual walkthrough](https://tweakcode.app/solutions/merge-intervals)**

## The problem in plain words

Each item is a range `[start, end]`, in any order. Combine every group of overlapping or touching ranges (one ends where the next starts) into a single range, and return the result sorted by start.

## The key idea

Overlaps are hard to see in random order but easy once the ranges are sorted by start: a range can only overlap the one you most recently kept.

So sort by start and sweep. If the next range starts at or before the end of the last merged range, stretch that range's end. Otherwise it's separate, so start a new one.

## Solution: Sort, Then Sweep

1. Sort the ranges by start.
2. For each range: if the result is empty or `range.start > last.end`, append it.
3. Otherwise set `last.end = max(last.end, range.end)`.
4. Return the result.

```python
class Solution:
    def merge(self, intervals: list[list[int]]) -> list[list[int]]:
        merged = []
        for start, end in sorted(intervals):
            if merged and start <= merged[-1][1]:
                merged[-1][1] = max(merged[-1][1], end)
            else:
                merged.append([start, end])
        return merged
```

**Time:** O(n log n) · **Space:** O(n) for the output (plus the sort)

## Common mistakes

- **Overwriting the end instead of taking the max** In `[1, 10]` followed by `[2, 3]`, the merged end must stay 10. Use `max`.
- **Treating touching ranges as separate** `[1, 4]` and `[4, 5]` share the point 4, so they merge. Compare with `<=`, not `<`.
- **Sorting by end** Sort by start. Sorting by end can put a wide range after the narrow ranges it covers.

## How to recognize this pattern

- Ranges, meetings, bookings that might overlap: sort by start, then sweep.
- After sorting, only the last kept range can interact with the next one.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/merge-intervals) has the slower approaches too (Repeated Pairwise Merging), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
