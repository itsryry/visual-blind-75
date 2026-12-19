# 125. Valid Palindrome

**Difficulty:** Easy · **Pattern:** Two Pointers · **LeetCode:** 125

> Step through this solution one move at a time: **[Valid Palindrome, visual walkthrough](https://tweakcode.app/solutions/valid-palindrome)**

## The problem in plain words

Ignore case, and ignore every character that isn't a letter or a digit. Return `true` if what's left reads the same forwards and backwards.

## The key idea

A palindrome mirrors around its middle: the first kept character must equal the last, the second the second-to-last, and so on.

Two pointers, one at each end, check those pairs directly. Each pointer skips characters that don't count, so you never build a cleaned copy of the string.

## Solution: Two Pointers

1. While `left < right`: advance `left` past non-alphanumerics, and move `right` back past them.
2. If the lowercased characters differ, return `false`.
3. Move both pointers inward. When they meet, return `true`.

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        left, right = 0, len(s) - 1
        while left < right:
            while left < right and not s[left].isalnum():
                left += 1
            while left < right and not s[right].isalnum():
                right -= 1
            if s[left].lower() != s[right].lower():
                return False
            left += 1
            right -= 1
        return True
```

**Time:** O(n) · **Space:** O(1)

## Common mistakes

- **Skipping past the other pointer** The inner skip loops need `left < right` too, or a string of only punctuation runs off the end.
- **Dropping digits** Digits count. `"0P"` is not a palindrome.
- **Treating an empty result as invalid** A string with nothing left after filtering reads the same both ways: return `true`.

## How to recognize this pattern

- Symmetry or mirror checks are two pointers moving inward.
- "Ignore some characters" means skip them in place instead of copying.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/valid-palindrome) has the slower approaches too (Clean, Then Reverse), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
