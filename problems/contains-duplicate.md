# 217. Contains Duplicate

**Difficulty:** Easy · **Pattern:** Arrays & Hashing · **LeetCode:** 217

> Step through this solution one move at a time: **[Contains Duplicate, visual walkthrough](https://tweakcode.app/solutions/contains-duplicate)**

## The problem in plain words

Return `true` if any value appears at least twice in `nums`, and `false` if every value is different.

## The key idea

A duplicate is a value you've already seen. Remembering what you've seen in a set makes "have I seen this?" a constant-time question.

Sorting works too: after sorting, equal values sit next to each other, so you only compare neighbours. It's slower but needs no extra memory if you can sort in place.

## Solution: Hash Set

1. Create an empty set `seen`.
2. For each `x`: if `x` is in `seen`, return `true`; otherwise add it.
3. Return `false`.

```python
class Solution:
    def containsDuplicate(self, nums: list[int]) -> bool:
        seen = set()
        for x in nums:
            if x in seen:
                return True
            seen.add(x)
        return False
```

**Time:** O(n) · **Space:** O(n)

## Common mistakes

- **Comparing a value with itself** In the brute force, start `j` at `i + 1`, not at `0`.
- **Building the whole set first** `len(set(nums)) != len(nums)` is correct and short, but it always scans everything; checking as you go can stop early.

## How to recognize this pattern

- "Does anything repeat?" or "are all values unique?"
- Membership checks inside a loop are a set lookup.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/contains-duplicate) has the slower approaches too (Brute Force, Sort and Compare Neighbours), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
