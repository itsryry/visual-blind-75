# 1. Two Sum

**Difficulty:** Easy · **Pattern:** Arrays & Hashing · **LeetCode:** 1

> Step through this solution one move at a time: **[Two Sum, visual walkthrough](https://tweakcode.app/solutions/two-sum)**

## The problem in plain words

Find two different positions in `nums` whose values add up to `target`, and return those two indices.

Exactly one pair works, and you can't use the same position twice, even if `nums[i] * 2 == target`.

## The key idea

For any number `x`, you already know the partner it needs: `target - x`. The question is just whether you've seen that partner before.

A hash map answers "have I seen this value, and where?" in constant time. So walk the array once, and for each number look up its partner before storing the number itself.

This is the hash map lookup pattern: trade a little memory for turning a search into a single lookup.

## Solution: Hash Map (One Pass)

1. Create an empty map `seen`.
2. For each index `i` and value `x`: if `target - x` is in `seen`, return `[seen[target - x], i]`.
3. Otherwise store `seen[x] = i` and keep going.

```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        seen = {}
        for i, x in enumerate(nums):
            partner = target - x
            if partner in seen:
                return [seen[partner], i]
            seen[x] = i
        return []
```

**Time:** O(n) · **Space:** O(n)

## Common mistakes

- **Storing before looking up** If you insert `nums[i]` first, a value that is exactly half of `target` will match itself.
- **Returning values instead of indices** The answer is the two positions, not the two numbers.
- **Sorting the array in place** Sorting loses the original indices. If you sort, sort `(value, index)` pairs instead.

## How to recognize this pattern

- "Find two items that combine to a target" in an unsorted array.
- You need positions back, so sorting in place is out.
- Any "have I seen the complement before?" question is a hash map lookup.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/two-sum) has the slower approaches too (Brute Force, Sorting with Two Pointers), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
