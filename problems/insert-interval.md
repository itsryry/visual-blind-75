# 57. Insert Interval

**Difficulty:** Medium · **Pattern:** Intervals · **LeetCode:** 57

> Step through this solution one move at a time: **[Insert Interval, visual walkthrough](https://tweakcode.app/solutions/insert-interval)**

## The problem in plain words

`intervals` is a list of non-overlapping ranges `[start, end]`, sorted by start. Insert `newInterval`, merge it with every range it overlaps or touches, and return the list, still sorted and non-overlapping.

Inserting `[5, 10]` into `[[1, 2], [4, 6], [9, 11]]` gives `[[1, 2], [4, 11]]`: the new range overlaps both `[4, 6]` and `[9, 11]`.

## The key idea

Because the list is sorted and has no overlaps, the existing ranges fall into three consecutive groups: those that end before the new range starts, those that overlap it, and those that start after it ends.

Copy the first group as is. Fold the middle group into the new range by taking the smallest start and the largest end. Append the merged range, then copy the rest. One left-to-right pass does all three.

## Solution: One Pass in Three Phases

1. While `intervals[i][1] < start`, copy and advance.
2. While `intervals[i][0] <= end`, set `start = min(...)`, `end = max(...)`, advance.
3. Append `[start, end]`, then the remaining ranges.

```python
class Solution:
    def insert(self, intervals: List[List[int]], newInterval: List[int]) -> List[List[int]]:
        result = []
        start, end = newInterval
        i = 0
        while i < len(intervals) and intervals[i][1] < start:
            result.append(intervals[i])
            i += 1
        while i < len(intervals) and intervals[i][0] <= end:
            start = min(start, intervals[i][0])
            end = max(end, intervals[i][1])
            i += 1
        result.append([start, end])
        result.extend(intervals[i:])
        return result
```

**Time:** O(n) · **Space:** O(n)

## Common mistakes

- **Off-by-one on touching ranges** `[1, 3]` and `[3, 5]` touch and must merge. Use `< start` to skip and `<= end` to merge.
- **Forgetting the empty list** With no existing ranges, both loops do nothing and the new range is the whole answer. Make sure it's still appended.
- **Only merging one neighbor** The new range can swallow many ranges. Keep merging in a loop until the next range starts past the merged end.

## How to recognize this pattern

- A sorted list of disjoint ranges and one change: insert, delete or update a range.
- Sorted input means the affected part is one contiguous block: copy before, fix the block, copy after.
- If the input weren't sorted, it becomes Merge Intervals with a sort first.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/insert-interval) has the slower approaches too (Append, Sort, Merge), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
