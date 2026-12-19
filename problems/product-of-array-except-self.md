# 238. Product of Array Except Self

**Difficulty:** Medium · **Pattern:** Arrays & Hashing · **LeetCode:** 238

> Step through this solution one move at a time: **[Product of Array Except Self, visual walkthrough](https://tweakcode.app/solutions/product-of-array-except-self)**

## The problem in plain words

Build an array where position `i` holds the product of every value in `nums` except `nums[i]`.

Two rules make it interesting: run in O(n) time, and don't divide.

## The key idea

The product of everything except `nums[i]` splits into two pieces: everything to the left of `i`, times everything to the right of `i`.

Both pieces can be built incrementally. One pass from the left fills each slot with its prefix product; a second pass from the right multiplies in the suffix product, carried in a single variable.

This is the prefix and suffix summaries pattern: precompute running totals from each side so every position can be answered in O(1).

## Solution: Prefix and Suffix Products

1. Set `answer[0] = 1`; for `i` from 1, set `answer[i] = answer[i - 1] * nums[i - 1]`.
2. Set `suffix = 1`; for `i` from the end down to 0, do `answer[i] *= suffix`, then `suffix *= nums[i]`.
3. Return `answer`.

```python
class Solution:
    def productExceptSelf(self, nums: list[int]) -> list[int]:
        n = len(nums)
        answer = [1] * n
        for i in range(1, n):
            answer[i] = answer[i - 1] * nums[i - 1]
        suffix = 1
        for i in range(n - 1, -1, -1):
            answer[i] *= suffix
            suffix *= nums[i]
        return answer
```

**Time:** O(n) · **Space:** O(1) beyond the output

## Common mistakes

- **Dividing the total product** Not allowed here, and it breaks on zeros: one zero makes the total 0, and dividing by zero is undefined.
- **Off-by-one in the prefix** `answer[i]` must exclude `nums[i]`, so it uses `nums[i - 1]`, and the first slot starts at `1`.
- **Updating the suffix too early** Multiply `answer[i]` by `suffix` before folding `nums[i]` into `suffix`.

## How to recognize this pattern

- "Everything except position i": combine a prefix and a suffix.
- "No division" plus O(n) is the giveaway for prefix and suffix products.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/product-of-array-except-self) has the slower approaches too (Brute Force), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
