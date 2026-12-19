# 1143. Longest Common Subsequence

**Difficulty:** Medium · **Pattern:** 2D Dynamic Programming · **LeetCode:** 1143

> Step through this solution one move at a time: **[Longest Common Subsequence, visual walkthrough](https://tweakcode.app/solutions/longest-common-subsequence)**

## The problem in plain words

A subsequence keeps some characters of a string, in their original order, and drops the rest. Return the length of the longest string that is a subsequence of both `text1` and `text2`, or 0 if they share nothing.

For `"kitchen"` and `"thicken"`, `"icen"` appears in order in both, so the answer is 4.

## The key idea

Compare the strings from the front. If the first characters match, use them: the answer is 1 plus the answer for the rest of both strings. If they differ, at least one of them isn't in the best subsequence, so drop one or the other and keep the better result.

That recursion asks about every pair of suffixes, and the same pairs come up again and again. There are only `m × n` pairs, so store each answer in a table. `dp[i][j]` is the answer for the first `i` characters of `text1` and the first `j` of `text2`.

## Solution: 2D Dynamic Programming

1. Create a `(m + 1) × (n + 1)` table of zeros.
2. For each `i` and `j` from 1, apply the match or max rule.
3. Return `dp[m][n]`.

```python
class Solution:
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:
        m, n = len(text1), len(text2)
        dp = [[0] * (n + 1) for _ in range(m + 1)]
        for i in range(1, m + 1):
            for j in range(1, n + 1):
                if text1[i - 1] == text2[j - 1]:
                    dp[i][j] = dp[i - 1][j - 1] + 1
                else:
                    dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
        return dp[m][n]
```

**Time:** O(m·n) · **Space:** O(m·n)

## Common mistakes

- **Confusing subsequence with substring** A subsequence can skip characters; a substring can't. Longest Common Substring resets to 0 on a mismatch instead of taking the max.
- **Off-by-one indexes** With the extra zero row and column, `dp[i][j]` compares `text1[i - 1]` and `text2[j - 1]`. Mixing table and string indexes is the usual bug.
- **Taking the match greedily from one side only** On a mismatch you must try dropping from either string. Always skipping in `text1` misses answers like `"ab"` vs `"ba"`.

## How to recognize this pattern

- Two strings or sequences, and the answer is about what they share in order: edit distance, diff tools, shortest common supersequence.
- The choices are "use both current items" or "skip one of them": a 2D table indexed by positions in each.
- A recursion on two indexes with overlapping calls is a cue to memoize or tabulate.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/longest-common-subsequence) has the slower approaches too (Recursion: Match or Drop), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
