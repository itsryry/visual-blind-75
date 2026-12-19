# 268. Missing Number

**Difficulty:** Easy · **Pattern:** Bit Manipulation · **LeetCode:** 268

> Step through this solution one move at a time: **[Missing Number, visual walkthrough](https://tweakcode.app/solutions/missing-number)**

## The problem in plain words

`nums` holds `n` distinct numbers taken from `0, 1, ..., n`. That range has `n + 1` numbers, so exactly one is absent. Return it.

For `nums = [4, 2, 0, 1]`, `n` is 4, the range is 0 to 4, and 3 is the one missing.

## The key idea

You know exactly which numbers should be there: 0 through `n`. So compare what should be there with what is there, without sorting and without a set.

One way is arithmetic: the full range sums to `n(n + 1)/2`, so subtract the array's sum. The other is XOR. `a ^ a` is 0 and `a ^ 0` is `a`, and order doesn't matter. XOR together every number from 0 to `n` and every value in `nums`. Each present number appears twice and cancels, leaving only the missing one.

The indexes `0..n-1` plus `n` itself are exactly the full range, so one loop can XOR in index `i` and value `nums[i]` together.

## Solution: XOR Cancellation

1. Set `missing = len(nums)`.
2. For each index `i` with value `x`, do `missing ^= i ^ x`.
3. Return `missing`.

```python
class Solution:
    def missingNumber(self, nums: List[int]) -> int:
        missing = len(nums)
        for i, x in enumerate(nums):
            missing ^= i ^ x
        return missing
```

**Time:** O(n) · **Space:** O(1)

## Common mistakes

- **Forgetting `n` itself** The indexes only reach `n - 1`, but `n` can be the missing number. Starting `missing` at `len(nums)` covers it. Starting at 0 gives wrong answers whenever `n` is missing.
- **Sorting first** Sorting and looking for the first gap works, but costs `O(n log n)` and changes or copies the input. The range is known in advance, so no sort is needed.
- **Overflow in the sum formula** In Java or C++, `n * (n + 1)` can overflow `int` for large `n`. Use `long`, subtract as you go, or use XOR.

## How to recognize this pattern

- The values come from a known range like `0..n` or `1..n`, and one or two are missing or duplicated.
- The follow-up asks for `O(1)` extra space and no changes to the input.
- Pairs should cancel: if everything appears an even number of times except one value, XOR everything together.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/missing-number) has the slower approaches too (Hash Set, Gauss Sum), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
