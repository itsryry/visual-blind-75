# 190. Reverse Bits

**Difficulty:** Easy · **Pattern:** Bit Manipulation · **LeetCode:** 190

> Step through this solution one move at a time: **[Reverse Bits, visual walkthrough](https://tweakcode.app/solutions/reverse-bits)**

## The problem in plain words

Write `n` as exactly 32 binary digits, with leading zeros. Reverse the order of those 32 digits and return the unsigned number they form.

For example, `6` is `...00110`. Its 1 bits are at positions 1 and 2. After reversing they sit at positions 30 and 29, so the answer is `2^30 + 2^29 = 1610612736`.

## The key idea

Reversing 32 bits means bit `i` moves to position `31 - i`. Bit 0 goes to 31, bit 1 goes to 30, and bit 31 goes to 0.

So loop over the 32 positions. Read bit `i` with `(n >> i) & 1` and write it into the answer at position `31 - i`. Unlike counting bits, every position matters here, including the zeros, so the loop always runs 32 times.

## Solution: Move Each Bit to Its Mirror Position

1. Start `result` at 0.
2. For `i` from 0 to 31, compute `bit = (n >> i) & 1` and do `result |= bit << (31 - i)`.
3. Return `result`.

```python
class Solution:
    def reverseBits(self, n: int) -> int:
        result = 0
        for i in range(32):
            bit = (n >> i) & 1
            result |= bit << (31 - i)
        return result
```

**Time:** O(1) · **Space:** O(1)

## Common mistakes

- **Stopping when `n` reaches 0** A loop like `while n:` stops early and loses the leading zeros that must become trailing zeros. Reversing `1` must give `2^31`, not `1`. Always run all 32 positions.
- **Signed integers in Java and JavaScript** Use `>>>` to read bits, since `>>` copies the sign bit. In JavaScript, `1 << 31` is negative, so build the answer with multiplication or finish with `result >>> 0`.
- **Reversing only the significant bits** `bin(n)[2:][::-1]` drops the leading zeros before reversing. Pad to 32 digits first, as the string approach does with `"032b"`.

## How to recognize this pattern

- The problem fixes a bit width, like 32-bit or 8-bit, and asks you to move, swap or mirror bit positions.
- Reading one bit is `(n >> i) & 1`; writing one is `result |= bit << j`. Most bit-shuffling problems are those two lines in a loop.
- A follow-up about calling the function many times points at precomputing a byte lookup table.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/reverse-bits) has the slower approaches too (Reverse the Binary String), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
