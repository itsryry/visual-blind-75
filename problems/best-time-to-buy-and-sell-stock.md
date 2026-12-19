# 121. Best Time to Buy and Sell Stock

**Difficulty:** Easy · **Pattern:** Sliding Window · **LeetCode:** 121

> Step through this solution one move at a time: **[Best Time to Buy and Sell Stock, visual walkthrough](https://tweakcode.app/solutions/best-time-to-buy-and-sell-stock)**

## The problem in plain words

You get one price per day. Pick one day to buy and a later day to sell so the difference, sell minus buy, is as large as possible.

If prices only fall or stay flat, no sale makes money, so the answer is `0`. You never have to trade.

## The key idea

Look at it from the selling side. If you sell on day `i`, the best you could have done is to buy at the cheapest price seen before day `i`.

So you don't need to remember every earlier price, only the lowest one so far. Walk the array once, keep that running minimum, and at each day ask: what would I make if I sold today? The best of those answers is the result.

This is the single-pass state tracking pattern: carry one value through a scan instead of comparing every pair.

## Solution: Running Minimum (One Pass)

1. Set `low` to the first price and `best = 0`.
2. For each `price`: update `best = max(best, price - low)`, then `low = min(low, price)`.
3. Return `best`.

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        low = prices[0]
        best = 0
        for price in prices:
            best = max(best, price - low)
            low = min(low, price)
        return best
```

**Time:** O(n) · **Space:** O(1)

## Common mistakes

- **Taking the global max minus the global min** The highest price may come before the lowest one. You can only sell after you buy, so order matters.
- **Returning a negative number** Start `best` at `0`, not at `prices[1] - prices[0]`. Not trading is always allowed.
- **Updating the minimum before checking the sale** It still gives the right answer here (the profit for that day is just `0`), but checking the sale first keeps the logic honest: you never sell on the buy day.

## How to recognize this pattern

- One buy and one later sell, or more generally: the best `later - earlier` difference in a sequence.
- n up to 10⁵ rules out comparing every pair, which points to a single pass.
- You only need the best answer, not which days, so one running value is enough.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/best-time-to-buy-and-sell-stock) has the slower approaches too (Brute Force), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
