# 647. Palindromic Substrings

**Difficulty:** Medium · **Pattern:** 1D Dynamic Programming · **LeetCode:** 647

> Step through this solution one move at a time: **[Palindromic Substrings, visual walkthrough](https://tweakcode.app/solutions/palindromic-substrings)**

## The problem in plain words

Count the substrings of `s` that read the same forwards and backwards. Substrings at different positions count separately, even if they contain the same letters.

For `"level"` the answer is 7: the 5 single letters, plus `"eve"` and `"level"`.

## The key idea

Checking every substring separately repeats a lot of work. Instead, notice that every palindrome has a middle: a single letter for odd lengths, or the gap between two letters for even lengths.

From each middle, grow outward one letter on each side while the two ends match. Each successful step is one more palindrome. The moment the ends differ, nothing wider around this middle can be a palindrome, so stop. A string of length `n` has `2n - 1` middles.

## Solution: Expand Around Every Middle

1. For each of the `2n - 1` centers, set `left` and `right`.
2. While both are in bounds and the letters match, add 1 to `count` and move both outward.
3. Return `count`.

```python
class Solution:
    def countSubstrings(self, s: str) -> int:
        count = 0
        for center in range(2 * len(s) - 1):
            left = center // 2
            right = left + center % 2
            while left >= 0 and right < len(s) and s[left] == s[right]:
                count += 1
                left -= 1
                right += 1
        return count
```

**Time:** O(n²) · **Space:** O(1)

## Common mistakes

- **Forgetting even-length palindromes** Expanding only from letters misses `"abba"`. Gaps between letters are middles too.
- **Counting only the widest palindrome per middle** Each successful step is its own palindrome: from the middle of `"level"` you count `"v"`, `"eve"` and `"level"`.
- **Deduplicating by text** Two equal substrings at different positions both count. Don't collect them in a set.

## How to recognize this pattern

- Count or find palindromic substrings (Longest Palindromic Substring uses the same expansion).
- A property that grows symmetrically from a middle: expand outward until it breaks.
- A brute force that checks every substring separately when neighboring substrings share almost all their work.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/palindromic-substrings) has the slower approaches too (Check Every Substring), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
