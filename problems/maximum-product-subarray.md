# 152. Maximum Product Subarray

**Difficulty:** Medium · **Pattern:** 1D Dynamic Programming · **LeetCode:** 152

> Step through this solution one move at a time: **[Maximum Product Subarray, visual walkthrough](https://tweakcode.app/solutions/maximum-product-subarray)**

## The problem in plain words

Return the largest product of any non-empty contiguous subarray of `nums`. The numbers can be negative or zero.

For `[3, -1, 4, -2, 1]` the answer is 24: `3 × -1 × 4 × -2`. The two negatives cancel.

## The key idea

Kadane's idea for sums, keeping the best run that ends at each index, almost works. The catch is negative numbers: multiplying by a negative turns the largest product into the smallest and the smallest into the largest.

So keep two values for the run ending here: `hi`, the largest product, and `lo`, the smallest. At each `x`, the new extremes come from three candidates: start fresh at `x`, extend `hi`, or extend `lo`. A zero resets both, because starting fresh beats multiplying by 0 later.

## Solution: Track the Largest and Smallest Product

1. Start `hi`, `lo` and `best` at `nums[0]`.
2. For each later `x`, compute the three candidates and set `hi`, `lo` from them together.
3. Update `best` with `hi` and return it.

```python
class Solution:
    def maxProduct(self, nums: List[int]) -> int:
        hi = lo = best = nums[0]
        for x in nums[1:]:
            candidates = (x, hi * x, lo * x)
            hi, lo = max(candidates), min(candidates)
            best = max(best, hi)
        return best
```

**Time:** O(n) · **Space:** O(1)

## Common mistakes

- **Tracking only the maximum** Kadane's sum version drops the run when it gets small. Here a very negative product is valuable: one more negative makes it the answer.
- **Updating `hi` before computing `lo`** If `hi` is overwritten first, `lo * x` and `hi * x` no longer come from the same step. Compute both candidates from the old values.
- **Starting `best` at 0** For `[-3]` the answer is -3. Start from `nums[0]`.

## How to recognize this pattern

- Kadane-style "best contiguous run" where the combine step can flip order, like products with negatives.
- When the best answer can come from the worst previous state, track both extremes.
- Zeros split the array into independent pieces; a fresh start at `x` handles them automatically.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/maximum-product-subarray) has the slower approaches too (Try Every Subarray), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
