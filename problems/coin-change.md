# 322. Coin Change

**Difficulty:** Medium · **Pattern:** 1D Dynamic Programming · **LeetCode:** 322

> Step through this solution one move at a time: **[Coin Change, visual walkthrough](https://tweakcode.app/solutions/coin-change)**

## The problem in plain words

You can use each coin value in `coins` as many times as you like. Return the fewest coins that add up to exactly `amount`, or `-1` if it can't be done.

## The key idea

Greedy (always take the biggest coin) fails: with coins `[1, 3, 4]` and amount 6, greedy takes 4 + 1 + 1 (3 coins) but 3 + 3 uses 2.

Instead, solve every smaller amount first. The best way to make `a` is one coin `c` plus the best way to make `a - c`, for whichever coin gives the fewest total. Fill a table from 0 up to `amount`.

This is unbounded knapsack: each amount is built from smaller amounts you've already solved.

## Solution: Bottom-Up Table

1. Create `dp` of size `amount + 1`, filled with `amount + 1` (a stand-in for infinity), and set `dp[0] = 0`.
2. For `a` from 1 to `amount`, for each coin `c <= a`: `dp[a] = min(dp[a], dp[a - c] + 1)`.
3. Return `dp[amount]` if it's still `<= amount`, else `-1`.

```python
class Solution:
    def coinChange(self, coins: list[int], amount: int) -> int:
        unreachable = amount + 1
        dp = [0] + [unreachable] * amount
        for a in range(1, amount + 1):
            for c in coins:
                if c <= a and dp[a - c] + 1 < dp[a]:
                    dp[a] = dp[a - c] + 1
        return dp[amount] if dp[amount] != unreachable else -1
```

**Time:** O(amount · k), for k coin types · **Space:** O(amount)

## Common mistakes

- **Going greedy** Taking the largest coin first is wrong for coin sets like `[1, 3, 4]`.
- **Using a huge number for infinity** `INT_MAX + 1` overflows in Java and C++. `amount + 1` is safe: no answer can need more coins than the amount.
- **Amount 0** Zero coins make zero, so the answer is `0`, not `-1`.

## How to recognize this pattern

- "Fewest items to reach an exact total, items reusable": unbounded knapsack DP over the total.
- A greedy counterexample is the hint that you need DP.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/coin-change) has the slower approaches too (Recursion over Coins), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
