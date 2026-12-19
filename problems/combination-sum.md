# 39. Combination Sum

**Difficulty:** Medium · **Pattern:** Backtracking · **LeetCode:** 39

> Step through this solution one move at a time: **[Combination Sum, visual walkthrough](https://tweakcode.app/solutions/combination-sum)**

## The problem in plain words

Given distinct positive `candidates` and a `target`, return every combination of candidates that adds up to `target`. Each number can be used any number of times. Two combinations are the same if they use the same numbers the same number of times.

For `[4, 3, 5]` and `target = 10`, the answer is `[[3, 3, 4], [5, 5]]`.

## The key idea

Build each combination one pick at a time and back up when it can't work: backtracking. The question is how to avoid finding `[3, 3, 4]` and `[3, 4, 3]` as different answers.

Pick numbers in non-decreasing order. After choosing `candidates[i]`, the next pick may only come from index `i` onward. Staying at `i` allows repeats; never going back means each combination is built in exactly one order. Sorting first also lets the loop stop the moment a number is bigger than what's left.

## Solution: Backtracking With a Start Index and Early Stop

1. Sort `candidates`.
2. `build(start, remaining)`: on 0, record a copy of `combo`.
3. For each `i` from `start`, break if too big; else push, recurse with `(i, remaining - candidates[i])`, pop.

```python
class Solution:
    def combinationSum(self, candidates: List[int], target: int) -> List[List[int]]:
        candidates.sort()
        result, combo = [], []
        def build(start, remaining):
            if remaining == 0:
                result.append(list(combo))
                return
            for i in range(start, len(candidates)):
                if candidates[i] > remaining:
                    break
                combo.append(candidates[i])
                build(i, remaining - candidates[i])
                combo.pop()
        build(0, target)
        return result
```

**Time:** O(2^(t/m)) · **Space:** O(t/m)

## Common mistakes

- **Duplicates in different orders** Restarting the loop at 0 on every call produces `[3, 3, 4]`, `[3, 4, 3]` and `[4, 3, 3]`. Start each branch at the current index.
- **Recursing with `i + 1`** That forbids reusing a number, which is Combination Sum II. Here the same number can repeat, so recurse with `i`.
- **Appending `combo` itself** `combo` keeps changing as you backtrack. Append a copy, or every stored answer ends up empty.

## How to recognize this pattern

- List every combination, subset or partition that meets a condition: backtracking.
- Order doesn't matter in the answer: pick in a fixed order with a start index.
- Sorted inputs plus a running remainder let you prune whole branches with a `break`.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/combination-sum) has the slower approaches too (Include or Skip Each Candidate), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
