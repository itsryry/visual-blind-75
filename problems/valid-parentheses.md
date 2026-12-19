# 20. Valid Parentheses

**Difficulty:** Easy · **Pattern:** Stack · **LeetCode:** 20

> Step through this solution one move at a time: **[Valid Parentheses, visual walkthrough](https://tweakcode.app/solutions/valid-parentheses)**

## The problem in plain words

The string holds only `(`, `)`, `[`, `]`, `{` and `}`. Decide whether every opening bracket is closed by the same kind, in the right order.

"Right order" means nesting: `([])` is fine, but `([)]` is not, because the `(` would close before the `[` inside it.

## The key idea

The bracket that must close next is always the most recent one still open. Most recent first is exactly what a stack gives you.

So push every opening bracket. When a closing bracket arrives, the top of the stack has to be its partner; pop it. Anything else, or anything left open at the end, means the string is invalid.

This is the stack pattern: keep unfinished work in arrival order and resolve the newest piece first.

## Solution: Stack (One Pass)

1. If `len(s)` is odd, return `false`.
2. For each character: if it's an opener, push it.
3. If it's a closer: if the stack is empty or the top isn't its partner, return `false`; otherwise pop.
4. At the end, return whether the stack is empty.

```python
class Solution:
    def isValid(self, s: str) -> bool:
        if len(s) % 2:
            return False
        partner = {")": "(", "]": "[", "}": "{"}
        stack = []
        for ch in s:
            if ch in partner:
                if not stack or stack[-1] != partner[ch]:
                    return False
                stack.pop()
            else:
                stack.append(ch)
        return not stack
```

**Time:** O(n) · **Space:** O(n)

## Common mistakes

- **Only counting brackets** Equal counts of each kind isn't enough: `([)]` has one of each but closes in the wrong order.
- **Forgetting the leftovers** A string like `((` never hits a mismatch. Check that the stack is empty at the end.
- **Popping an empty stack** A closer that arrives first, as in `)(`, has nothing to match. Check for an empty stack before popping.

## How to recognize this pattern

- Matching or nesting: brackets, tags, function calls, undo history.
- "The most recent unfinished thing must finish first" is a stack.
- A single left-to-right scan where each item either opens or closes something.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/valid-parentheses) has the slower approaches too (Repeatedly Remove Pairs), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
