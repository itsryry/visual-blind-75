# 53. Maximum Subarray

**Difficulty:** Medium · **Pattern:** Greedy · **LeetCode:** 53

> Step through this solution one move at a time: **[Maximum Subarray, visual walkthrough](https://tweakcode.app/solutions/maximum-subarray)**

## The problem in plain words

Return the largest sum of a non-empty run of consecutive values in `nums`. If every value is negative, the answer is the largest single value.

## The key idea

Walk left to right and ask, at each position: what's the best run that ends exactly here?

It's either `nums[i]` alone, or `nums[i]` added to the best run ending at `i - 1`. If that previous run is negative, it can only drag you down, so you drop it and start fresh.

This is Kadane's algorithm, a one-variable dynamic programme: the best run ending here, and the best seen anywhere.

## Solution: Kadane's Algorithm

1. Set `current = best = nums[0]`.
2. For each later value `x`: `current = max(x, current + x)`, then `best = max(best, current)`.
3. Return `best`.

```python
class Solution:
    def maxSubArray(self, nums: list[int]) -> int:
        current = best = nums[0]
        for x in nums[1:]:
            current = max(x, current + x)
            best = max(best, current)
        return best
```

**Time:** O(n) · **Space:** O(1)

## Common mistakes

- **Starting best at 0** With all negative values the answer is negative. Start from `nums[0]`, not `0`.
- **Resetting to 0 instead of to x** `current = max(0, current + x)` silently allows an empty run. Restart at `x` so the run is never empty.
- **Skipping the first element** If you initialise from `nums[0]`, loop from index 1 so it isn't counted twice.

## How to recognize this pattern

- "Best contiguous sum/product": track the best run ending at each index.
- A negative running total is a sign to restart.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/maximum-subarray) has the slower approaches too (Try Every Start), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
