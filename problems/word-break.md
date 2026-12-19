# 139. Word Break

**Difficulty:** Medium · **Pattern:** 1D Dynamic Programming · **LeetCode:** 139

> Step through this solution one move at a time: **[Word Break, visual walkthrough](https://tweakcode.app/solutions/word-break)**

## The problem in plain words

Return `true` if `s` can be cut into pieces where every piece is a word from `wordDict`. Words can be reused as many times as you like.

## The key idea

Ask about prefixes. The first `i` characters can be split if some earlier cut `j` is splittable and the piece `s[j:i]` is a word.

That gives a table `ok[i]` built from left to right, starting with `ok[0] = true` (the empty prefix). The answer is `ok[len(s)]`.

Trying all splits recursively explores the same suffixes again and again; the table computes each prefix once.

## Solution: Bottom-Up DP over Prefixes

1. Put the words in a set and note `longest`, the longest word length.
2. Set `ok[0] = true`.
3. For `i` from 1 to `n`: for `j` from `max(0, i - longest)` to `i - 1`, if `ok[j]` and `s[j:i]` is a word, set `ok[i] = true` and stop.
4. Return `ok[n]`.

```python
class Solution:
    def wordBreak(self, s: str, wordDict: list[str]) -> bool:
        words = set(wordDict)
        longest = max(map(len, words), default=0)
        n = len(s)
        ok = [True] + [False] * n
        for i in range(1, n + 1):
            for j in range(max(0, i - longest), i):
                if ok[j] and s[j:i] in words:
                    ok[i] = True
                    break
        return ok[n]
```

**Time:** O(n · L²), for string length n and longest word L (each slice costs up to L) · **Space:** O(n + total dictionary size)

## Common mistakes

- **Greedy longest match** With words `car`, `ca`, `rs` and string `cars`, matching `car` first leaves `s`, which fails; `ca` + `rs` works. You need to try every cut.
- **Forgetting ok[0]** The empty prefix is always splittable. Without `ok[0] = true`, nothing else can become true.

## How to recognize this pattern

- "Can this string be split into valid pieces?": DP over prefixes.
- When recursion revisits the same suffix, cache by position.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/word-break) has the slower approaches too (Recursion on the Remaining Suffix), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
