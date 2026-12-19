# 11. Container With Most Water

**Difficulty:** Medium · **Pattern:** Two Pointers · **LeetCode:** 11

> Step through this solution one move at a time: **[Container With Most Water, visual walkthrough](https://tweakcode.app/solutions/container-with-most-water)**

## The problem in plain words

Each `height[i]` is a wall standing at position `i`. Two walls `i < j` hold `(j - i) * min(height[i], height[j])` units of water. Return the most water any pair can hold.

## The key idea

Start with the widest pair: the first and last wall. The water is capped by the shorter wall.

Now ask which wall to move inward. Moving the taller one can't help: the width shrinks and the height is still capped by the same short wall. Only moving the shorter wall has any chance of finding a taller partner.

So always move the shorter side. Each step rules out every pair that uses that short wall, which is why one pass is enough.

## Solution: Two Pointers from the Ends

1. Set `left = 0`, `right = n - 1`, `best = 0`.
2. While `left < right`: update `best` with `(right - left) * min(height[left], height[right])`.
3. If `height[left] < height[right]`, move `left` up; otherwise move `right` down.
4. Return `best`.

```python
class Solution:
    def maxArea(self, height: list[int]) -> int:
        left, right = 0, len(height) - 1
        best = 0
        while left < right:
            best = max(best, (right - left) * min(height[left], height[right]))
            if height[left] < height[right]:
                left += 1
            else:
                right -= 1
        return best
```

**Time:** O(n) · **Space:** O(1)

## Common mistakes

- **Moving the taller wall** It can only lose width without raising the cap. Always move the shorter side.
- **Using the taller wall for height** Water spills over the shorter wall, so the height is `min`, not `max`.
- **Confusing it with Trapping Rain Water** This problem picks two walls and ignores everything between them. Trapping Rain Water sums water over every position.

## How to recognize this pattern

- "Best pair" where the score depends on distance and the smaller of two values: two pointers from both ends.
- If you can prove one side can never improve, move the other side.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/container-with-most-water) has the slower approaches too (Brute Force), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
