# 153. Find Minimum in Rotated Sorted Array

**Difficulty:** Medium · **Pattern:** Binary Search · **LeetCode:** 153

> Step through this solution one move at a time: **[Find Minimum in Rotated Sorted Array, visual walkthrough](https://tweakcode.app/solutions/find-minimum-in-rotated-sorted-array)**

## The problem in plain words

`nums` holds distinct values that were sorted ascending and then rotated, for example `[3, 4, 5, 1, 2]`. Return the smallest value in O(log n) time.

## The key idea

The minimum is where the order "drops". Compare the middle with the rightmost value.

If `nums[mid] > nums[right]`, the drop is somewhere to the right of `mid`, so the minimum is in `mid + 1…right`. Otherwise `mid…right` is sorted, so the minimum is at `mid` or to its left. Each comparison halves the range.

## Solution: Binary Search Against the Right End

1. Set `left = 0`, `right = n - 1`.
2. While `left < right`: `mid = (left + right) // 2`.
3. If `nums[mid] > nums[right]`, set `left = mid + 1`; otherwise set `right = mid`.
4. Return `nums[left]`.

```python
class Solution:
    def findMin(self, nums: list[int]) -> int:
        left, right = 0, len(nums) - 1
        while left < right:
            mid = (left + right) // 2
            if nums[mid] > nums[right]:
                left = mid + 1
            else:
                right = mid
        return nums[left]
```

**Time:** O(log n) · **Space:** O(1)

## Common mistakes

- **Setting right = mid - 1** `mid` itself might be the minimum. Keep it in the range with `right = mid`.
- **Comparing with nums[left]** It's possible but needs extra cases for an unrotated array. Comparing with `nums[right]` works uniformly.
- **Using left <= right** With `right = mid`, a `<=` loop never ends when `left == right`. Use `left < right`.

## How to recognize this pattern

- "Rotated sorted" + "find the turning point": binary search on which side the drop is.
- If mid might be the answer, shrink with `right = mid`, not `mid - 1`.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/find-minimum-in-rotated-sorted-array) has the slower approaches too (Linear Scan), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
