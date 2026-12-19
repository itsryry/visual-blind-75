# 269. Alien Dictionary

**Difficulty:** Hard · **Pattern:** Graphs · **LeetCode:** 269

> Step through this solution one move at a time: **[Alien Dictionary, visual walkthrough](https://tweakcode.app/solutions/alien-dictionary)**

## The problem in plain words

`words` is sorted in an alien language that uses lowercase English letters in an unknown order. Return a string with every letter that appears, in an order consistent with the sorting. If several orders fit, return the one that comes first in normal `a`–`z` order. If no order fits, return `""`.

For `["bca", "bcd", "ad", "acc", "dc"]` the answer is `"badc"`.

## The key idea

Compare each pair of neighboring words. The first position where they differ tells you one rule: the letter in the earlier word comes before the letter in the later word. Nothing after that position says anything.

Each rule is an arrow between letters, and you need an order where every arrow points forward: a topological sort. Repeatedly take a letter with no arrows pointing in, remove its arrows, and continue. A min-heap of ready letters gives the alphabetically smallest valid order. If letters remain that never become ready, the rules contain a cycle.

One trap: if a word is followed by its own prefix, like `"abc"` then `"ab"`, the list can't be sorted under any alphabet, so the answer is `""`.

## Solution: Kahn's Algorithm With a Min-Heap

1. Collect letters and build arrows from the first difference of each neighboring pair; return `""` if a longer word comes before its own prefix.
2. Heapify the letters with in-degree 0.
3. Pop, append, and release neighbors until the heap is empty.
4. Return the order if it includes every letter, else `""`.

```python
import heapq

class Solution:
    def alienOrder(self, words: List[str]) -> str:
        letters = sorted(set("".join(words)))
        after = {ch: set() for ch in letters}
        indegree = {ch: 0 for ch in letters}
        for a, b in zip(words, words[1:]):
            for x, y in zip(a, b):
                if x != y:
                    if y not in after[x]:
                        after[x].add(y)
                        indegree[y] += 1
                    break
            else:
                if len(a) > len(b):
                    return ""
        ready = [ch for ch in letters if indegree[ch] == 0]
        heapq.heapify(ready)
        order = []
        while ready:
            ch = heapq.heappop(ready)
            order.append(ch)
            for y in sorted(after[ch]):
                indegree[y] -= 1
                if indegree[y] == 0:
                    heapq.heappush(ready, y)
        return "".join(order) if len(order) == len(letters) else ""
```

**Time:** O(C) · **Space:** O(1)

## Common mistakes

- **Using more than the first difference** Only the first mismatched position of a word pair is informative. `"ab"` before `"cd"` says a < c, not b < d.
- **Missing the prefix case** `["abc", "ab"]` is invalid under any alphabet. When one word is a prefix of the next, it must come first.
- **Counting a repeated rule twice** Two word pairs can give the same arrow. Add it to the in-degree only the first time, or the letter never reaches 0.
- **Dropping letters with no rules** Every letter that appears in `words` must be in the answer, even if no comparison mentions it.

## How to recognize this pattern

- Ordering items from pairwise "X comes before Y" facts: course schedules, build order, task dependencies.
- Kahn's algorithm doubles as cycle detection: anything left unprocessed is on a cycle.
- "Smallest" or "lexicographically first" valid order: replace the queue with a min-heap.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/alien-dictionary) has the slower approaches too (Repeatedly Scan for a Free Letter), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
