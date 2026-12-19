# 198. House Robber

**Difficulty:** Medium · **Pattern:** 1D Dynamic Programming · **LeetCode:** 198

> Step through this solution one move at a time: **[House Robber, visual walkthrough](https://tweakcode.app/solutions/house-robber)**

## The problem in plain words

Houses stand in a row with `nums[i]` cash in house `i`. You can't take from two neighbouring houses. Return the largest total you can take.

## The key idea

At house `i` there are two choices. Skip it, and your best is whatever you had through house `i - 1`. Take it, and you add `nums[i]` to the best through house `i - 2`, since `i - 1` is now off limits.

So `best(i) = max(best(i - 1), best(i - 2) + nums[i])`. Like Climbing Stairs, each step only looks back two places, so two variables are enough.

## Solution: Bottom-Up with Two Variables

1. Set `prev2 = 0`, `prev1 = 0`.
2. For each `x`: `current = max(prev1, prev2 + x)`, then `prev2 = prev1`, `prev1 = current`.
3. Return `prev1`.

```python
class Solution:
    def rob(self, nums: list[int]) -> int:
        prev2, prev1 = 0, 0
        for x in nums:
            prev2, prev1 = prev1, max(prev1, prev2 + x)
        return prev1
```

**Time:** O(n) · **Space:** O(1)

## Common mistakes

- **Greedy: take every other house** In `[2, 1, 1, 9]`, odd and even positions give 3 and 10, but the best is 11 (houses 0 and 3). Gaps can be longer than one.
- **Updating in the wrong order** Compute the new value from the old `prev1` and `prev2` before overwriting either.

## How to recognize this pattern

- "Pick items, but no two adjacent": take-or-skip DP.
- Each decision only depends on the last two states, so two variables replace the table.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/house-robber) has the slower approaches too (Recursion (Take or Skip)), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
