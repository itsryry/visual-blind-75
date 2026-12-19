# 49. Group Anagrams

**Difficulty:** Medium · **Pattern:** Arrays & Hashing · **LeetCode:** 49

> Step through this solution one move at a time: **[Group Anagrams, visual walkthrough](https://tweakcode.app/solutions/group-anagrams)**

## The problem in plain words

Put words into groups so that two words share a group exactly when one is a rearrangement of the other.

LeetCode accepts the groups in any order. The code below sorts each group and then the groups by their first word, which gives one fixed answer that's easy to compare.

## The key idea

Anagrams look different but share something: the same letters. If every word is turned into a canonical key that all of its anagrams share, grouping becomes a dictionary from key to list of words.

Two keys work. The sorted letters (`"eat"` → `"aet"`) are simple. A tuple of 26 letter counts avoids sorting each word.

## Solution: Hash Map by Sorted Key

1. Create a map from key to list.
2. For each word, compute `key = sorted letters` and append the word to `groups[key]`.
3. Sort each group, then order the groups by first word, and return them.

```python
class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        groups = {}
        for word in strs:
            key = "".join(sorted(word))
            groups.setdefault(key, []).append(word)
        result = [sorted(group) for group in groups.values()]
        return sorted(result, key=lambda g: g[0])
```

**Time:** O(n · k log k), for n words of length up to k (plus sorting the output) · **Space:** O(n · k)

## Common mistakes

- **Using a list as a dictionary key** In Python, `sorted(word)` returns a list, which can't be a key. Join it into a string or turn it into a tuple.
- **Forgetting duplicates** The same word can appear twice; both copies belong in the group.
- **Mixing up empty strings** `""` is a valid word whose key is `""`. It gets its own group like any other.

## How to recognize this pattern

- "Group items that are equivalent under some rule": design a canonical key and bucket by it.
- Anagram questions almost always reduce to sorted letters or letter counts.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/group-anagrams) has the slower approaches too (Compare Every Pair), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
