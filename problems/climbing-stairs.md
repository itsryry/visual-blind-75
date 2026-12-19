# 70. Climbing Stairs

**Difficulty:** Easy · **Pattern:** 1D Dynamic Programming · **LeetCode:** 70

> Step through this solution one move at a time: **[Climbing Stairs, visual walkthrough](https://tweakcode.app/solutions/climbing-stairs)**

## The problem in plain words

A staircase has `n` steps and each move climbs 1 or 2 steps. Count the different move sequences that end exactly on step `n`.

## The key idea

Think about the last move. To stand on step `n`, you came from step `n - 1` (a 1-step) or from step `n - 2` (a 2-step). So `ways(n) = ways(n - 1) + ways(n - 2)`.

That's the Fibonacci recurrence. Written as plain recursion it recomputes the same steps exponentially many times; building up from the bottom computes each step once and only needs the last two values.

## Solution: Bottom-Up with Two Variables

1. Set `prev = 1` (ways to reach step 0) and `curr = 1` (step 1).
2. Repeat for steps 2…n: `prev, curr = curr, prev + curr`.
3. Return `curr`.

```python
class Solution:
    def climbStairs(self, n: int) -> int:
        prev, curr = 1, 1
        for _ in range(2, n + 1):
            prev, curr = curr, prev + curr
        return curr
```

**Time:** O(n) · **Space:** O(1)

## Common mistakes

- **Wrong base cases** There is exactly one way to climb 0 or 1 steps. Getting these off by one shifts the whole sequence.
- **Stopping at plain recursion** It's the right idea and the wrong cost. Interviewers expect you to spot the repeated work and remove it.

## How to recognize this pattern

- "Count the ways" where each choice shrinks the problem: write the recurrence, then memoise or go bottom-up.
- If the recurrence only looks back a fixed number of steps, keep just those values.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/climbing-stairs) has the slower approaches too (Plain Recursion, Memoised Recursion), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
