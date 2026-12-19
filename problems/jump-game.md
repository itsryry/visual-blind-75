# 55. Jump Game

**Difficulty:** Medium · **Pattern:** Greedy · **LeetCode:** 55

> Step through this solution one move at a time: **[Jump Game, visual walkthrough](https://tweakcode.app/solutions/jump-game)**

## The problem in plain words

You start at index 0 of `nums`. From index `i` you can jump forward any distance from 0 up to `nums[i]`. Return `true` if you can reach the last index, otherwise `false`.

`[1, 3, 0, 0, 2, 1]` is reachable (0 → 1 → 4 → 5). `[2, 1, 0, 3]` is not: every route lands on the 0 at index 2 and gets stuck.

## The key idea

You don't need to know which jumps to make, only how far you could possibly get. Keep `reach`, the furthest index reachable so far. Every index up to `reach` is reachable too, because you can always jump short.

Scan left to right. If the current index is beyond `reach`, nothing before it could get there, so the end is unreachable. Otherwise extend `reach` to `i + nums[i]`. If the scan finishes, the last index was within reach.

## Solution: Greedy Furthest Reach

1. Set `reach = 0`.
2. For each index `i`: if `i > reach`, return `false`; else set `reach = max(reach, i + nums[i])`.
3. Return `true`.

```python
class Solution:
    def canJump(self, nums: List[int]) -> bool:
        reach = 0
        for i, jump in enumerate(nums):
            if i > reach:
                return False
            reach = max(reach, i + jump)
        return True
```

**Time:** O(n) · **Space:** O(1)

## Common mistakes

- **Always taking the longest jump** Jumping as far as possible each time can land on a 0 that a shorter jump would have avoided. Track reachability, not one route.
- **Checking the stuck condition after updating** Test `i > reach` before extending `reach` with `nums[i]`. An unreachable index must not contribute its jump.
- **Treating 0 as an automatic failure** A 0 is only a problem if nothing jumps over it. `[3, 0, 0, 0]` is reachable.

## How to recognize this pattern

- You only need to know whether something is reachable or possible, not the exact sequence of moves.
- Each position extends a range of what's reachable: keep the best boundary so far.
- Jump Game II (fewest jumps) uses the same reach idea, counted in levels like a BFS.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/jump-game) has the slower approaches too (Mark Good Positions From the End), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
