# 424. Longest Repeating Character Replacement

**Difficulty:** Medium · **Pattern:** Sliding Window · **LeetCode:** 424

> Step through this solution one move at a time: **[Longest Repeating Character Replacement, visual walkthrough](https://tweakcode.app/solutions/longest-repeating-character-replacement)**

## The problem in plain words

`s` is a string of uppercase letters, and you may change up to `k` characters into any other letter. Return the length of the longest substring that can be made into a single repeated letter.

For `s = "BAAAB"` and `k = 1`, change one B to A to get `"AAAA"`, so the answer is 4.

## The key idea

Look at any window of the string. The cheapest way to make it one letter is to keep its most common letter and change everything else. So the window needs `length - top` changes, where `top` is the count of its most frequent letter.

A window is valid when `length - top <= k`. Slide a window across `s`: grow it on the right, and when it needs more than `k` changes, shrink it from the left. The largest valid window is the answer.

One subtle point: `top` never has to go down when the window shrinks. A smaller `top` can only shrink valid windows, and the answer only improves when some letter's count beats the old `top`.

## Solution: Sliding Window With the Top Count

1. For each `right`, add `s[right]` to the counts and update `top`.
2. While `(right - left + 1) - top > k`, remove `s[left]` and move `left` right.
3. Record the window length as a candidate answer.

```python
class Solution:
    def characterReplacement(self, s: str, k: int) -> int:
        count = {}
        left = top = best = 0
        for right, ch in enumerate(s):
            count[ch] = count.get(ch, 0) + 1
            top = max(top, count[ch])
            while (right - left + 1) - top > k:
                count[s[left]] -= 1
                left += 1
            best = max(best, right - left + 1)
        return best
```

**Time:** O(n) · **Space:** O(1)

## Common mistakes

- **Recomputing the top count on every shrink** Scanning all 26 counts after each move still works, at a 26x cost. Keeping `top` as a running maximum is enough, because a stale `top` never lets the answer grow past a truly valid window.
- **Counting changes as `k` minus something** The number of changes a window needs is its length minus its most common letter, not the number of distinct letters. `"AABA"` has two letters but needs only one change.
- **Using `if` instead of `while` to shrink** With a running `top`, one step is enough, but writing `while` keeps the code correct if you later change how `top` is tracked.

## How to recognize this pattern

- The answer is the longest contiguous substring or subarray that satisfies a budget, like "at most `k` changes" or "at most `k` distinct".
- Growing the window can only make the condition harder to meet, and shrinking can only make it easier.
- The validity check fits in a few counters you can update as letters enter and leave.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/longest-repeating-character-replacement) has the slower approaches too (Check Every Substring), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
