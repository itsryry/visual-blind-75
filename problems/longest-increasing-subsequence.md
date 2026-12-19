# 300. Longest Increasing Subsequence

**Difficulty:** Medium · **Pattern:** 1D Dynamic Programming · **LeetCode:** 300

> Step through this solution one move at a time: **[Longest Increasing Subsequence, visual walkthrough](https://tweakcode.app/solutions/longest-increasing-subsequence)**

## The problem in plain words

Pick values from `nums` without changing their order, so each picked value is strictly larger than the previous one. Return the most values you can pick.

The values you pick don't have to be next to each other.

## The key idea

The classic DP: `best[i]` = length of the longest increasing subsequence that ends at `nums[i]`. It's 1 plus the best `best[j]` over earlier `j` with a smaller value. That's O(n²).

The faster idea keeps `tails`: `tails[k]` is the smallest possible last value of an increasing subsequence of length `k + 1`. Smaller tails are always better, because they leave more room to extend. `tails` stays sorted, so each new value can find its place with binary search: replace the first tail that's `>= x`, or append if `x` is bigger than all of them.

The length of `tails` is the answer. (The contents of `tails` aren't necessarily a real subsequence, only its length is meaningful.)

## Solution: Patience Sorting with Binary Search

1. Set `tails = []`.
2. For each `x`: find `k`, the first index with `tails[k] >= x`.
3. If `k == len(tails)`, append `x`; otherwise set `tails[k] = x`.
4. Return `len(tails)`.

```python
from bisect import bisect_left


class Solution:
    def lengthOfLIS(self, nums: list[int]) -> int:
        tails = []
        for x in nums:
            k = bisect_left(tails, x)
            if k == len(tails):
                tails.append(x)
            else:
                tails[k] = x
        return len(tails)
```

**Time:** O(n log n) · **Space:** O(n)

## Common mistakes

- **Using bisect_right** The sequence must strictly increase, so an equal value replaces a tail rather than extending. Use the first position `>= x` (`bisect_left`, `lower_bound`).
- **Reading tails as the answer** `tails` holds the best ending value for each length, not an actual subsequence. Only its length is the answer.
- **Confusing subsequence with subarray** Picked values can be far apart. A contiguous run is a different, easier problem.

## How to recognize this pattern

- "Longest increasing / non-decreasing subsequence": O(n²) DP, or tails with binary search for O(n log n).
- Box nesting, envelope stacking and chain problems often reduce to an LIS.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/longest-increasing-subsequence) has the slower approaches too (O(n²) Dynamic Programming), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
