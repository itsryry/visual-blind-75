# 3. Longest Substring Without Repeating Characters

**Difficulty:** Medium · **Pattern:** Sliding Window · **LeetCode:** 3

> Step through this solution one move at a time: **[Longest Substring Without Repeating Characters, visual walkthrough](https://tweakcode.app/solutions/longest-substring-without-repeating-characters)**

## The problem in plain words

Find the longest run of consecutive characters in `s` where no character appears twice, and return its length. An empty string gives `0`.

## The key idea

Keep a window `[left, right]` that never contains a repeat. Grow it one character at a time from the right.

When the new character already appears inside the window, the window has to start just after that earlier copy. Remembering each character's last index lets you jump `left` there directly instead of shrinking one step at a time.

This is the sliding window pattern: a range that only moves forward, so every character is added and removed at most once.

## Solution: Sliding Window with Last Index

1. Set `left = 0`, `best = 0`, and an empty map `last`.
2. For each `right`: if `s[right]` is in `last` and `last[s[right]] >= left`, set `left = last[s[right]] + 1`.
3. Set `last[s[right]] = right` and update `best = max(best, right - left + 1)`.

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        last = {}
        left = 0
        best = 0
        for right, ch in enumerate(s):
            if ch in last and last[ch] >= left:
                left = last[ch] + 1
            last[ch] = right
            best = max(best, right - left + 1)
        return best
```

**Time:** O(n) · **Space:** O(k), for k distinct characters

## Common mistakes

- **Moving left backwards** In `"abba"`, the second `a` was last seen at index 0, which is already left of the window. Only jump when that index is `>= left`.
- **Counting a subsequence** The characters must be consecutive. `"pwke"` isn't a substring of `"pwwkew"`.
- **Forgetting the empty string** The loop never runs and `best` stays `0`, which is correct, as long as you don't index `s[0]`.

## How to recognize this pattern

- "Longest/shortest contiguous run with a property": sliding window.
- A repeat inside the window tells you exactly where the new window must start.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/longest-substring-without-repeating-characters) has the slower approaches too (Check Every Substring), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
