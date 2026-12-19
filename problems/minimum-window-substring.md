# 76. Minimum Window Substring

**Difficulty:** Hard · **Pattern:** Sliding Window · **LeetCode:** 76

> Step through this solution one move at a time: **[Minimum Window Substring, visual walkthrough](https://tweakcode.app/solutions/minimum-window-substring)**

## The problem in plain words

Return the shortest substring of `s` that contains every character of `t`, counting repeats: if `t` has two A's, the window needs two A's. Return `""` if no such window exists.

For `s = "SPLASHPAD"` and `t = "AAD"` the answer is `"ASHPAD"`.

## The key idea

Checking every substring is cubic. Instead slide a window: grow it on the right until it contains everything `t` needs, then shrink it from the left as far as it stays valid. The shortest valid window seen along the way is the answer.

Keep `need[ch]`, how many more of each character the window still lacks (negative means spares), and `missing`, the total still lacking. A character entering the window lowers `missing` only if it was still needed; one leaving raises it only if that makes it needed again. Both checks are `O(1)`, and each index enters and leaves the window once.

## Solution: Sliding Window With a Missing Count

1. Count `t` into `need`; `missing = len(t)`.
2. Extend `right`, updating `need` and `missing`.
3. While nothing is missing, update the best window and shrink from `left`.
4. Return the best window or `""`.

```python
class Solution:
    def minWindow(self, s: str, t: str) -> str:
        need = {}
        for ch in t:
            need[ch] = need.get(ch, 0) + 1
        missing = len(t)
        best = (0, -1)
        left = 0
        for right, ch in enumerate(s):
            if need.get(ch, 0) > 0:
                missing -= 1
            need[ch] = need.get(ch, 0) - 1
            while missing == 0:
                if best[1] < 0 or right - left < best[1] - best[0]:
                    best = (left, right)
                need[s[left]] += 1
                if need[s[left]] > 0:
                    missing += 1
                left += 1
        return s[best[0]:best[1] + 1] if best[1] >= 0 else ""
```

**Time:** O(m + n) · **Space:** O(k)

## Common mistakes

- **Ignoring repeated characters in `t`** `t = "AAD"` needs two A's. A set of required characters isn't enough; keep counts.
- **Counting every match against `missing`** A third A doesn't help when two are needed. Decrement `missing` only when `need[ch]` was still positive, and increment it only when giving a character back makes it positive again.
- **Recording the window after shrinking** Update the best answer while the window is still valid, before removing `s[left]`.

## How to recognize this pattern

- The shortest (or longest) substring or subarray that satisfies a counting condition.
- Expanding the window can only help the condition and shrinking can only hurt it: grow right, shrink left.
- Replace "check every count" with one running counter of how many requirements are still unmet.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/minimum-window-substring) has the slower approaches too (Check Every Window), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
