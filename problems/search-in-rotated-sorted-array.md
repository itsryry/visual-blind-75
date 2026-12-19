# 33. Search in Rotated Sorted Array

**Difficulty:** Medium · **Pattern:** Binary Search · **LeetCode:** 33

> Step through this solution one move at a time: **[Search in Rotated Sorted Array, visual walkthrough](https://tweakcode.app/solutions/search-in-rotated-sorted-array)**

## The problem in plain words

`nums` holds distinct values that were sorted ascending, then rotated: some suffix moved to the front, like `[4, 5, 6, 7, 0, 1, 2]`. Return the index of `target`, or `-1` if it's missing, in O(log n) time.

## The key idea

Pick the middle. The rotation point can only be on one side of it, so at least one half, `left…mid` or `mid…right`, is still in normal sorted order.

You can tell which by comparing `nums[left]` with `nums[mid]`. Once you know the sorted half, a simple range check says whether `target` lives there. If yes, search that half; if not, search the other. Either way you discard half the array each step.

## Solution: Modified Binary Search

1. Set `left = 0`, `right = n - 1`.
2. While `left <= right`: `mid = (left + right) // 2`. If `nums[mid] == target`, return `mid`.
3. If the left half is sorted, check whether `target` is inside it and move `right` or `left` accordingly.
4. Otherwise do the mirror check on the right half.
5. Return `-1`.

```python
class Solution:
    def search(self, nums: list[int], target: int) -> int:
        left, right = 0, len(nums) - 1
        while left <= right:
            mid = (left + right) // 2
            if nums[mid] == target:
                return mid
            if nums[left] <= nums[mid]:
                if nums[left] <= target < nums[mid]:
                    right = mid - 1
                else:
                    left = mid + 1
            else:
                if nums[mid] < target <= nums[right]:
                    left = mid + 1
                else:
                    right = mid - 1
        return -1
```

**Time:** O(log n) · **Space:** O(1)

## Common mistakes

- **Using < instead of <= for the sorted-left test** When `left == mid` (two elements left), `nums[left] <= nums[mid]` must count as sorted, or you go the wrong way.
- **Fuzzy range checks** Write both ends of the range: `nums[left] <= target < nums[mid]`. One-sided checks send you into the unsorted half.
- **Finding the pivot first, then searching** Works in O(log n) too, but it's two binary searches and twice the chance of an off-by-one.

## How to recognize this pattern

- "Sorted, then rotated" plus O(log n): binary search that first decides which half is sorted.
- Distinct values matter: with duplicates the sorted-half test can fail, which is a different problem.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/search-in-rotated-sorted-array) has the slower approaches too (Linear Scan), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
