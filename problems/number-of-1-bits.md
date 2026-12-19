# 191. Number of 1 Bits

**Difficulty:** Easy · **Pattern:** Bit Manipulation · **LeetCode:** 191

> Step through this solution one move at a time: **[Number of 1 Bits, visual walkthrough](https://tweakcode.app/solutions/number-of-1-bits)**

## The problem in plain words

Write the non-negative integer `n` in binary and count how many of its digits are `1`. This count is called the Hamming weight, or population count.

For example, `13` is `1101` in binary, so the answer is `3`.

## The key idea

The obvious way checks every bit: look at the lowest bit with `n & 1`, shift right, repeat. That always takes as many steps as there are bit positions, 32 for a 32-bit number.

The trick is that `n - 1` flips the lowest 1 bit of `n` to 0 and turns every 0 below it into a 1. The bits above it are untouched. So `n & (n - 1)` is `n` with exactly its lowest 1 bit removed.

Repeat that until `n` is 0 and count the repetitions. The loop runs once per 1 bit, so a number like `2^30` takes one step instead of 31.

## Solution: Clear the Lowest 1 Bit (Brian Kernighan)

1. Start `count` at 0.
2. While `n` is not 0, set `n = n & (n - 1)` and add 1 to `count`.
3. Return `count`.

```python
class Solution:
    def hammingWeight(self, n: int) -> int:
        count = 0
        while n:
            n &= n - 1
            count += 1
        return count
```

**Time:** O(k) · **Space:** O(1)

## Common mistakes

- **Using `n & (n - 1)` without understanding it** Interviewers often ask why it works. Be ready to show one example on paper: `12` is `1100`, `11` is `1011`, and `1100 & 1011` is `1000`. The lowest 1 is gone and nothing else changed.
- **Signed shifts in Java and JavaScript** If the input can have its top bit set, `>>` copies the sign bit and the bit-by-bit loop never reaches 0. Use `>>>` for the shift approach. The `n & (n - 1)` loop doesn't shift, so it ends either way.
- **Converting to a string** `bin(n).count('1')` passes, but it builds a string and skips the point of the question. Mention it, then write the bit version.

## How to recognize this pattern

- The problem asks about the binary form of a number: how many bits are set, whether it's a power of two, or which bits differ.
- You need to touch only the set bits, not every position. `n & (n - 1)` is the tool for that.
- Power of two checks are the same trick: `n > 0 and n & (n - 1) == 0`.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/number-of-1-bits) has the slower approaches too (Check Every Bit), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
