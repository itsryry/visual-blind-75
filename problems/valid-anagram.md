# 242. Valid Anagram

**Difficulty:** Easy · **Pattern:** Arrays & Hashing · **LeetCode:** 242

> Step through this solution one move at a time: **[Valid Anagram, visual walkthrough](https://tweakcode.app/solutions/valid-anagram)**

## The problem in plain words

Return `true` if `t` uses exactly the same characters as `s`, each the same number of times, just in a different order.

## The key idea

Two strings are anagrams when their character counts match. Order doesn't matter, only how many of each character there are.

So count the characters of `s`, subtract the characters of `t`, and check that every count lands back on zero. If the lengths differ, you can answer `false` before counting anything.

## Solution: Count Characters

1. If the lengths differ, return `false`.
2. For each position `i`, increment `count[s[i]]` and decrement `count[t[i]]`.
3. Return whether every count is `0`.

```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        if len(s) != len(t):
            return False
        count = {}
        for a, b in zip(s, t):
            count[a] = count.get(a, 0) + 1
            count[b] = count.get(b, 0) - 1
        return all(value == 0 for value in count.values())
```

**Time:** O(n) · **Space:** O(k), where k is the number of distinct characters

## Common mistakes

- **Checking only that the same letters appear** `aab` and `abb` use the same letters but different counts.
- **Ignoring case rules** Here `A` and `a` are different characters. Don't lowercase unless the problem says so.

## How to recognize this pattern

- "Same characters, different order": compare counts, not positions.
- A fixed alphabet means the count table has constant size.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/valid-anagram) has the slower approaches too (Sort Both Strings), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
