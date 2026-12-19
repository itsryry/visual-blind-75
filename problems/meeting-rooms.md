# 252. Can Attend Meetings

**Difficulty:** Easy · **Pattern:** Intervals · **LeetCode:** 252

> Step through this solution one move at a time: **[Can Attend Meetings, visual walkthrough](https://tweakcode.app/solutions/meeting-rooms)**

## The problem in plain words

Each interval `[start, end]` is a meeting that runs from `start` up to, but not including, `end`, so one meeting may begin exactly when another ends. Return `true` if one person can attend all of them, meaning no two overlap.

`[[9, 12], [1, 4], [3, 6]]` is `false`, because `[1, 4]` and `[3, 6]` overlap from 3 to 4. `[[4, 6], [0, 4], [8, 10]]` is `true`.

## The key idea

In an unsorted list, any meeting could clash with any other. Sort by start time, and a meeting can only clash with the one right before it: if it doesn't overlap its predecessor, every earlier meeting ended even sooner.

So after sorting, one pass comparing each start with the previous end answers the question.

## Solution: Sort by Start, Check Neighbors

1. Sort the intervals by start.
2. For each `i` from 1, return `false` if `intervals[i][0] < intervals[i - 1][1]`.
3. Return `true`.

```python
class Solution:
    def canAttendMeetings(self, intervals: List[List[int]]) -> bool:
        intervals.sort(key=lambda x: x[0])
        for i in range(1, len(intervals)):
            if intervals[i][0] < intervals[i - 1][1]:
                return False
        return True
```

**Time:** O(n log n) · **Space:** O(1)

## Common mistakes

- **Treating back-to-back meetings as a clash** `[0, 4]` then `[4, 6]` is fine: the end is exclusive. Use `<`, not `<=`.
- **Sorting by end time** The neighbor check relies on start order. Sorting by end can put a long early meeting after short ones and miss the overlap.
- **Subtraction comparators overflowing** In Java, `a[0] - b[0]` can overflow for large or negative times. Use `Integer.compare`.

## How to recognize this pattern

- Intervals or time ranges, and the question is whether any of them overlap.
- Sorting by start time turns "any pair" into "adjacent pairs".
- If the question becomes how many rooms are needed, that's Meeting Rooms II: add a min-heap of end times.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/meeting-rooms) has the slower approaches too (Compare Every Pair), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
