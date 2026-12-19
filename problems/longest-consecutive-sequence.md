# 128. Longest Consecutive Sequence

**Difficulty:** Medium · **Pattern:** Arrays & Hashing · **LeetCode:** 128

> Step through this solution one move at a time: **[Longest Consecutive Sequence, visual walkthrough](https://tweakcode.app/solutions/longest-consecutive-sequence)**

## The problem in plain words

Return the length of the longest run of consecutive integers, like 4, 5, 6, 7, that you can make from the values in `nums`. Order in the array doesn't matter, and repeats count once.

The target is O(n) time, so sorting is off the table.

## The key idea

Put every value in a set. Now a run can be counted by stepping `x, x + 1, x + 2, …` while each next value is in the set.

The trick is to only start counting at the beginning of a run: a value `x` whose `x - 1` is not in the set. Every run is then walked exactly once, so the total work stays linear.

## Solution: Hash Set, Count from Run Starts

1. Put all values in a set.
2. For each value `x` in the set: if `x - 1` is in the set, skip it.
3. Otherwise count `length` while `x + length` is in the set, and keep the best.

```python
class Solution:
    def longestConsecutive(self, nums: list[int]) -> int:
        values = set(nums)
        best = 0
        for x in values:
            if x - 1 in values:
                continue
            length = 1
            while x + length in values:
                length += 1
            best = max(best, length)
        return best
```

**Time:** O(n) · **Space:** O(n)

## Common mistakes

- **Counting up from every value** Without the `x - 1` check, a run of length n is re-counted from each of its values: O(n²) in the worst case.
- **Iterating over nums instead of the set** With many duplicates, looping over `nums` repeats run starts. Loop over the set.
- **Empty input** Return `0`, not `1`.

## How to recognize this pattern

- "Consecutive values, any order, O(n)": a set plus a smart starting point.
- If sorting would solve it but O(n) is required, think hash set.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/longest-consecutive-sequence) has the slower approaches too (Sort and Scan), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
