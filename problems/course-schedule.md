# 207. Course Schedule

**Difficulty:** Medium · **Pattern:** Graphs · **LeetCode:** 207

> Step through this solution one move at a time: **[Course Schedule, visual walkthrough](https://tweakcode.app/solutions/course-schedule)**

## The problem in plain words

Courses are numbered `0` to `numCourses - 1`. A pair `[a, b]` means course `b` must come before course `a`. Return `true` if there's an order that takes every course, and `false` if the requirements loop.

## The key idea

Draw an arrow from each prerequisite to the course that needs it. A valid order exists exactly when this directed graph has no cycle.

Kahn's algorithm finds an order directly: a course with no remaining prerequisites can be taken now. Take it, remove its arrows, and repeat. If you manage to take every course, there was no cycle; if you get stuck with courses left, those courses form one.

This is topological sorting.

## Solution: Kahn's Algorithm (BFS Topological Sort)

1. Build adjacency lists and in-degree counts.
2. Queue every course with in-degree `0`.
3. Pop a course, increment `taken`, and decrement the in-degree of each dependent, queueing those that reach `0`.
4. Return whether `taken == numCourses`.

```python
from collections import deque


class Solution:
    def canFinish(self, numCourses: int, prerequisites: list[list[int]]) -> bool:
        graph = [[] for _ in range(numCourses)]
        indegree = [0] * numCourses
        for course, before in prerequisites:
            graph[before].append(course)
            indegree[course] += 1
        queue = deque(c for c in range(numCourses) if indegree[c] == 0)
        taken = 0
        while queue:
            node = queue.popleft()
            taken += 1
            for nxt in graph[node]:
                indegree[nxt] -= 1
                if indegree[nxt] == 0:
                    queue.append(nxt)
        return taken == numCourses
```

**Time:** O(V + E), for V courses and E prerequisites · **Space:** O(V + E)

## Common mistakes

- **Reversing the edge** `[a, b]` means b before a, so the arrow goes from `b` to `a`, and `a` gets the in-degree.
- **Two states instead of three in DFS** A plain visited flag can't tell "on my current path" from "finished earlier", so it reports false cycles.
- **Forgetting isolated courses** Courses with no prerequisites at all still count toward `numCourses`; they start in the queue.

## How to recognize this pattern

- Dependencies, prerequisites, build order: a directed graph and a topological sort.
- "Is it possible?" means detect a cycle; "give an order" means return the topological order.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/course-schedule) has the slower approaches too (DFS Cycle Detection), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
