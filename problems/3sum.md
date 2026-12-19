# 15. 3Sum

**Difficulty:** Medium · **Pattern:** Two Pointers · **LeetCode:** 15

> Step through this solution one move at a time: **[3Sum, visual walkthrough](https://tweakcode.app/solutions/3sum)**

## The problem in plain words

Find every distinct triplet of values, from three different positions, that adds up to `0`.

"Distinct" is about values: `[-1, 0, 1]` counts once even if the array has several ways to make it. The code below writes each triplet in ascending order and returns them sorted, which is one fixed form of the answer.

## The key idea

Fix the smallest value of the triplet, `nums[i]`. Then you need two later values that sum to `-nums[i]`: that's Two Sum on the rest of the array.

After sorting, Two Sum is two pointers moving inward: too small, move the left pointer up; too big, move the right pointer down. Sorting also makes duplicates adjacent, so skipping repeats is just "is this the same as the previous value?"

## Solution: Sort + Two Pointers

1. Sort `nums`.
2. For each `i`: if `nums[i] > 0`, stop (three positives can't sum to 0). If `nums[i] == nums[i - 1]`, skip.
3. Set `left = i + 1`, `right = n - 1`. While `left < right`, compare the sum with `0`: move `left` up if smaller, `right` down if larger.
4. On a match, record it, then move `left` and `right` inward past duplicates.

```python
class Solution:
    def threeSum(self, nums: list[int]) -> list[list[int]]:
        nums = sorted(nums)
        result = []
        n = len(nums)
        for i in range(n - 2):
            if nums[i] > 0:
                break
            if i > 0 and nums[i] == nums[i - 1]:
                continue
            left, right = i + 1, n - 1
            while left < right:
                total = nums[i] + nums[left] + nums[right]
                if total < 0:
                    left += 1
                elif total > 0:
                    right -= 1
                else:
                    result.append([nums[i], nums[left], nums[right]])
                    left += 1
                    right -= 1
                    while left < right and nums[left] == nums[left - 1]:
                        left += 1
                    while left < right and nums[right] == nums[right + 1]:
                        right -= 1
        return result
```

**Time:** O(n²) · **Space:** O(1) beyond the output (O(n) if sorting needs a copy)

## Common mistakes

- **Duplicate triplets** Skip a repeated `nums[i]`, and after a match skip repeated values at both pointers. Missing either produces the same triplet twice.
- **Skipping duplicates before the first use** Compare `nums[i]` with `nums[i - 1]`, not `nums[i + 1]`; the latter skips valid triplets like `[-1, -1, 2]`.
- **Using a hash set of triplets as the main tool** It works, but it hides the duplicate logic interviewers want to see and costs extra memory.

## How to recognize this pattern

- "k values that sum to a target": sort, fix k − 2 values, two pointers for the last pair.
- "No duplicate answers" plus sorting means skip-equal-neighbours.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/3sum) has the slower approaches too (Brute Force with a Set), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
