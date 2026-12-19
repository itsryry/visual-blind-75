# 347. Top K Frequent Elements

**Difficulty:** Medium · **Pattern:** Arrays & Hashing · **LeetCode:** 347

> Step through this solution one move at a time: **[Top K Frequent Elements, visual walkthrough](https://tweakcode.app/solutions/top-k-frequent-elements)**

## The problem in plain words

Return the `k` values that occur most often in `nums`, most frequent first.

LeetCode accepts any order and guarantees no ties at the cutoff. The code below breaks ties toward the smaller value, so the answer is always the same list.

## The key idea

First count how often each value appears. After that the question is only about the counts: pick the `k` largest.

Sorting all distinct values by count works. Faster is bucket sort: a count can't exceed `n`, so put each value in bucket `count` and read buckets from high to low until you have `k` values.

## Solution: Bucket by Frequency

1. Count occurrences.
2. Put each distinct value in `buckets[count]`.
3. Walk counts from `n` down to `1`, appending each bucket's values in ascending order, until you have `k` values.

```python
class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        count = {}
        for x in nums:
            count[x] = count.get(x, 0) + 1
        buckets = [[] for _ in range(len(nums) + 1)]
        for value, freq in count.items():
            buckets[freq].append(value)
        result = []
        for freq in range(len(nums), 0, -1):
            for value in sorted(buckets[freq]):
                result.append(value)
                if len(result) == k:
                    return result
        return result
```

**Time:** O(n) (plus sorting inside each bucket, which is small) · **Space:** O(n)

## Common mistakes

- **Returning counts instead of values** The answer is the values themselves, not how often they appear.
- **Sizing buckets by the number of distinct values** A value can appear up to `n` times, so you need `n + 1` buckets.
- **Reaching for a heap first** A size-`k` min-heap gives O(n log k) and is a fine answer, but bucket sort is linear and simpler to get right.

## How to recognize this pattern

- "Top k", "most frequent", "k largest": count, then heap or buckets.
- Counts bounded by n are a hint that bucket sort beats comparison sorting.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/top-k-frequent-elements) has the slower approaches too (Count, Then Sort), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
