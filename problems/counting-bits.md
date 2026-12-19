# 338. Counting Bits

**Difficulty:** Easy · **Pattern:** Bit Manipulation · **LeetCode:** 338

> Step through this solution one move at a time: **[Counting Bits, visual walkthrough](https://tweakcode.app/solutions/counting-bits)**

## The problem in plain words

Given `n`, return an array of length `n + 1` where the value at index `i` is the number of 1 bits in `i`, for every `i` from `0` to `n`.

For `n = 6`, the numbers 0 to 6 in binary are `0, 1, 10, 11, 100, 101, 110`, so the answer is `[0, 1, 1, 2, 1, 2, 2]`.

## The key idea

You could count the bits of every number separately, but the numbers share structure. Shifting `i` right by one, `i >> 1`, drops its last binary digit. That gives a smaller number, so its count is already in the array.

The count for `i` is the count for `i >> 1`, plus one if the dropped digit was a 1. The dropped digit is `i & 1`. That makes each entry one lookup: `ans[i] = ans[i >> 1] + (i & 1)`.

## Solution: Dynamic Programming on the Last Bit

1. Create `ans` of length `n + 1`, filled with 0.
2. For `i` from 1 to `n`, set `ans[i] = ans[i >> 1] + (i & 1)`.
3. Return `ans`.

```python
class Solution:
    def countBits(self, n: int) -> List[int]:
        ans = [0] * (n + 1)
        for i in range(1, n + 1):
            ans[i] = ans[i >> 1] + (i & 1)
        return ans
```

**Time:** O(n) · **Space:** O(1)

## Common mistakes

- **Starting the loop at 0** `0 >> 1` is 0, so `ans[0]` would read itself. It happens to give 0, but start at 1 so the base case is clearly the initial value.
- **Operator precedence** Write `ans[i >> 1] + (i & 1)` with the parentheses. In Python, Java and C++, `+` binds tighter than `&`, so `ans[i >> 1] + i & 1` means `(ans[i >> 1] + i) & 1`.
- **Missing the other recurrence** `ans[i] = ans[i & (i - 1)] + 1` also works: `i & (i - 1)` removes the lowest 1 bit. Either is fine; knowing both shows you understand why they work.

## How to recognize this pattern

- You need an answer for every number from 0 to `n`, and each answer can be built from a smaller number's answer.
- Bit operations like `i >> 1` or `i & (i - 1)` turn a number into a smaller one in a single step, which makes them natural DP transitions.
- A follow-up that asks for linear time, or forbids built-ins like `popcount`, is pointing at reusing earlier results.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/counting-bits) has the slower approaches too (Count Each Number Separately), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
