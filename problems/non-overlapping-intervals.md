# 435. Non-overlapping Intervals

**Difficulty:** Medium · **Pattern:** Intervals · **LeetCode:** 435

> Step through this solution one move at a time: **[Non-overlapping Intervals, visual walkthrough](https://tweakcode.app/solutions/non-overlapping-intervals)**

## The problem in plain words

Return the fewest ranges to delete from `intervals` so that none of the rest overlap. Ranges that only share an endpoint, like `[1, 3]` and `[3, 5]`, don't overlap.

For `[[1, 4], [2, 3], [3, 6], [5, 7]]` the answer is 2: keep `[2, 3]` and `[3, 6]`, delete the other two.

## The key idea

Deleting the fewest ranges is the same as keeping the most ranges that don't overlap. That's the classic activity-selection problem.

Greedy works: among the ranges that fit after what you've kept, always keep the one that ends earliest. Ending early leaves the most room for later ranges, so it is never worse than any other choice. Sort by end, keep a range when it starts at or after the last kept end, and count the rest as deletions.

## Solution: Greedy by Earliest End

1. Sort by end and set `last_end` to negative infinity.
2. For each range, keep it if `start >= last_end`, else add 1 to `removed`.
3. Return `removed`.

```python
class Solution:
    def eraseOverlapIntervals(self, intervals: List[List[int]]) -> int:
        intervals.sort(key=lambda x: x[1])
        removed = 0
        last_end = float("-inf")
        for start, end in intervals:
            if start >= last_end:
                last_end = end
            else:
                removed += 1
        return removed
```

**Time:** O(n log n) · **Space:** O(1)

## Common mistakes

- **Sorting by start and keeping the first** A long range that starts first can block many short ones. Sorting by start works only if, on a clash, you keep the one with the smaller end.
- **Treating shared endpoints as overlap** Use `start >= last_end`. `[1, 3]` and `[3, 5]` can both stay.
- **Counting kept ranges instead of removed** The question asks how many to delete: `n` minus the number kept.

## How to recognize this pattern

- Keep the most non-overlapping ranges, or remove the fewest: sort by end and take greedily.
- Minimum Number of Arrows to Burst Balloons is the same greedy with a different overlap rule.
- When a greedy choice "leaves the most room", prove it by swapping: replacing any choice with an earlier-ending one never hurts.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/non-overlapping-intervals) has the slower approaches too (DP on Sorted Ranges), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
