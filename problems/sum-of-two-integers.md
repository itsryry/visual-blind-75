# 371. Sum of Two Integers

**Difficulty:** Medium · **Pattern:** Bit Manipulation · **LeetCode:** 371

> Step through this solution one move at a time: **[Sum of Two Integers, visual walkthrough](https://tweakcode.app/solutions/sum-of-two-integers)**

## The problem in plain words

Return `a + b` without using the `+` or `-` operators. The inputs can be negative.

The point is to build an adder out of bitwise operations, the way a CPU does.

## The key idea

Add two binary numbers column by column, as you would on paper. In each column, `0 + 0 = 0`, `0 + 1 = 1` and `1 + 1 = 0` with a 1 carried left. The digit written down is exactly XOR, and a carry happens exactly where both bits are 1, which is AND.

So `a ^ b` is the sum ignoring carries, and `(a & b) << 1` is the carries moved to the column they land in. Their sum is still `a + b`. Repeat with those two numbers until there are no carries left; the carries move left each round, so this ends within 32 rounds.

Java, C++ and JavaScript wrap at 32 bits on their own, so negatives just work. Python integers never overflow, so a negative carry would shift left forever; masking to 32 bits fixes that.

## Solution: Bitwise Adder (XOR + Carry)

1. Mask `a` and `b` to 32 bits.
2. While `b` is not 0: `carry = ((a & b) << 1) & mask`, then `a = a ^ b`, then `b = carry`.
3. If `a` fits in 31 bits return it; otherwise return `~(a ^ mask)`.

```python
class Solution:
    def getSum(self, a: int, b: int) -> int:
        mask = 0xFFFFFFFF
        a, b = a & mask, b & mask
        while b:
            carry = ((a & b) << 1) & mask
            a = a ^ b
            b = carry
        return a if a <= 0x7FFFFFFF else ~(a ^ mask)
```

**Time:** O(1) · **Space:** O(1)

## Common mistakes

- **Infinite loop in Python with negatives** Without the mask, a negative carry keeps shifting left and never becomes 0, because Python integers have no fixed width. Mask every intermediate value to 32 bits.
- **Returning the masked value** After masking, `-5` is stored as `4294967291`. Convert back: if bit 31 is set, the answer is `~(a ^ mask)`.
- **Updating `a` before computing the carry** The carry needs the old `a`. Compute `carry` first, or update both at once with tuple assignment.

## How to recognize this pattern

- The problem bans arithmetic operators, or asks you to implement addition, subtraction or multiplication yourself.
- XOR is addition without carry; AND finds where carries happen. Most "build arithmetic from bits" questions start there.
- Anything about fixed-width integers in Python needs an explicit mask.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/sum-of-two-integers) has the slower approaches too (One Column at a Time (Ripple Adder)), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
