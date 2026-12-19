# 213. House Robber II

**Difficulty:** Medium · **Pattern:** 1D Dynamic Programming · **LeetCode:** 213

> Step through this solution one move at a time: **[House Robber II, visual walkthrough](https://tweakcode.app/solutions/house-robber-ii)**

## The problem in plain words

Same as House Robber, but the houses stand in a circle, so the first and last houses are neighbors too. You can't rob two neighboring houses. Return the largest total you can take.

For `[5, 2, 3, 9, 4]` the answer is 14 (5 and 9). Taking 5, 3 and 4 isn't allowed, because 4 and 5 are now neighbors.

## The key idea

The circle only adds one rule: you can't take both the first and the last house. So any valid plan either leaves out the first house or leaves out the last house (or both).

That splits the circle into two ordinary streets: `nums[1:]` and `nums[:-1]`. Solve each with the straight-line House Robber method and return the larger answer.

For one street, walk the houses keeping two totals: `take`, the best if this house is robbed, and `skip`, the best if it isn't. Robbing a house requires the previous one skipped, so `take = skip + x`, and `skip = max(take, skip)` from before.

## Solution: Two Linear Passes With Take/Skip

1. If there is one house, return it.
2. `line(houses)`: for each `x`, set `take, skip = skip + x, max(take, skip)`; return `max(take, skip)`.
3. Return `max(line(nums[1:]), line(nums[:-1]))`.

```python
class Solution:
    def rob(self, nums: List[int]) -> int:
        if len(nums) == 1:
            return nums[0]
        def line(houses):
            take, skip = 0, 0
            for x in houses:
                take, skip = skip + x, max(take, skip)
            return max(take, skip)
        return max(line(nums[1:]), line(nums[:-1]))
```

**Time:** O(n) · **Space:** O(1)

## Common mistakes

- **Forgetting the single house** With one house, both `nums[1:]` and `nums[:-1]` are empty and the answer would be 0. Return `nums[0]` first.
- **Updating `take` before reading it** The new `skip` needs the old `take`. Update both together (tuple assignment) or save the new value in a temporary first.
- **Trying to patch the circle inside one pass** Tracking "did I take the first house?" through one pass is possible but easy to get wrong. Two independent passes are simpler to explain and prove.

## How to recognize this pattern

- A House Robber-style choice (take or skip, no two neighbors) on a circular array.
- A circle where only the wrap-around adjacency is the problem: break it into two straight lines that each drop one end.
- Each position's decision depends only on the previous one or two: constant-space DP.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/house-robber-ii) has the slower approaches too (Recursion on Both Streets), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
