# 91. Decode Ways

**Difficulty:** Medium · **Pattern:** 1D Dynamic Programming · **LeetCode:** 91

> Step through this solution one move at a time: **[Decode Ways, visual walkthrough](https://tweakcode.app/solutions/decode-ways)**

## The problem in plain words

Letters were encoded as numbers, `A = 1` through `Z = 26`, and written next to each other. Given the digit string `s`, return how many different letter strings it could have come from. A `0` can only appear as part of 10 or 20.

`"1215"` has 5 decodings: 1 2 1 5, 12 1 5, 1 21 5, 1 2 15 and 12 15. `"304"` has none, because 30 and a lone 0 are both invalid.

## The key idea

Decode from left to right. The last letter of any decoding used either the last digit alone (if it isn't 0) or the last two digits together (if they form 10 to 26).

So the count for the first `i` digits is: the count for the first `i - 1` (when digit `i` works alone), plus the count for the first `i - 2` (when the last two digits work as a pair). That's a Fibonacci-like recurrence with conditions, filled in from `dp[0] = 1`.

## Solution: Prefix DP Table

1. Create `dp` of length `n + 1`, with `dp[0] = 1`.
2. For `i` from 1 to `n`, apply the one-digit and two-digit rules.
3. Return `dp[n]`.

```python
class Solution:
    def numDecodings(self, s: str) -> int:
        n = len(s)
        dp = [1] + [0] * n
        for i in range(1, n + 1):
            if s[i - 1] != "0":
                dp[i] += dp[i - 1]
            if i >= 2 and "10" <= s[i - 2:i] <= "26":
                dp[i] += dp[i - 2]
        return dp[n]
```

**Time:** O(n) · **Space:** O(n)

## Common mistakes

- **Treating `0` as a letter** There's no letter for 0. A single `0` adds nothing; it only counts inside 10 or 20. `"06"` is not 6.
- **Accepting `"01"` through `"09"` as pairs** Check the pair is at least 10, not just at most 26. Comparing the strings `"10" <= pair <= "26"` handles both ends.
- **Starting with `dp[0] = 0`** The empty prefix has exactly one decoding (the empty one). With 0, every count stays 0.

## How to recognize this pattern

- Count the ways to split a string or sequence when each piece can be one of a few lengths.
- Climbing Stairs with rules about which steps are allowed: the count at `i` sums the counts at `i - 1` and `i - 2` when those steps are legal.
- Exponential recursion over "take one or take two" choices is a cue for a 1D DP.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/decode-ways) has the slower approaches too (Recursion: One Digit or Two), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
