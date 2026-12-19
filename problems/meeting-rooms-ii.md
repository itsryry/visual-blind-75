# 253. Meeting Rooms II

**Difficulty:** Medium · **Pattern:** Intervals · **LeetCode:** 253

> Step through this solution one move at a time: **[Meeting Rooms II, visual walkthrough](https://tweakcode.app/solutions/meeting-rooms-ii)**

## The problem in plain words

Each interval `[start, end]` holds a room from `start` up to, but not including, `end`, so a new meeting can use a room the moment another meeting there ends. Return the fewest rooms that fit every meeting.

For `[[9, 12], [10, 11], [11, 13], [14, 15]]` the answer is 2: `[9, 12]` and `[10, 11]` overlap, `[11, 13]` reuses the room `[10, 11]` frees, and `[14, 15]` comes later.

## The key idea

The answer is the largest number of meetings happening at the same moment. Process meetings in order of start time, like a scheduler would. When a meeting starts, it can reuse a room only if some room's meeting has already ended.

The best room to check is the one that frees up earliest. A min-heap of end times gives you that in `O(log n)`: if its smallest end is at or before the new start, take that room over; otherwise open a new one. The heap's size at the end is the number of rooms you opened.

## Solution: Sort by Start + Min-Heap of End Times

1. Sort intervals by start.
2. For each meeting, pop the heap's smallest end if it is `<= start`.
3. Push the meeting's end.
4. Return the heap's size.

```python
import heapq

class Solution:
    def minMeetingRooms(self, intervals: List[List[int]]) -> int:
        intervals.sort(key=lambda x: x[0])
        ends = []
        for start, end in intervals:
            if ends and ends[0] <= start:
                heapq.heappop(ends)
            heapq.heappush(ends, end)
        return len(ends)
```

**Time:** O(n log n) · **Space:** O(n)

## Common mistakes

- **Using `<` instead of `<=` to free a room** A meeting ending at 11 frees its room for one starting at 11. Pop when `end <= start`.
- **Popping every finished meeting** Popping all ended meetings also works but isn't needed: popping at most one per new meeting keeps the heap size equal to the rooms in use at peak.
- **Sorting by end time** Meetings must be assigned in start order. Sorting by end can assign a later meeting a room before an earlier one has been placed.

## How to recognize this pattern

- The answer is the maximum number of overlapping intervals: rooms, platforms, servers, CPU slots.
- You repeatedly need the earliest finishing item among those in progress: a min-heap of end times.
- A sweep over sorted start and end events is an equivalent heap-free version.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/meeting-rooms-ii) has the slower approaches too (Count Overlaps at Every Start), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
