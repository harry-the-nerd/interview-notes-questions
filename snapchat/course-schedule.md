# Course Schedule

**Difficulty:** Medium · **Reported in:** Snapchat Phone Screen interviews · **Same as:** [LeetCode 207](https://leetcode.com/problems/course-schedule/)

## Problem

You are given an array `prerequisites` where `prerequisites[i] = [a, b]` indicates that you **must** take course `b` first if you want to take course `a`.

The pair `[0, 1]`, indicates that must take course `1` before taking course `0`.

There are a total of `numCourses` courses you are required to take, labeled from `0` to `numCourses - 1`.

Return `true` if it is possible to finish all courses, otherwise return `false`.

## Examples

### Example 1

**Input:**

```text
numCourses = 2, prerequisites = [[0,1]]
```

**Output:**

```text
true
```

**Explanation:**

First take course 1 (no prerequisites) and then take course 0.

### Example 2

**Input:**

```text
numCourses = 2, prerequisites = [[0,1],[1,0]]
```

**Output:**

```text
false
```

**Explanation:**

In order to take course 1 you must take course 0, and to take course 0 you must take course 1. So it is impossible.

## Constraints

- `1 <= numCourses <= 1000`
- `0 <= prerequisites.length <= 1000`
- `prerequisites[i].length == 2`
- `0 <= a[i], b[i] < numCourses`
- All `prerequisite` pairs are **unique**.

## Approach
Use topological sorting (Kahn's algorithm). Build a graph of prerequisites and an indegree count for each course. Repeatedly take courses with indegree 0 and reduce the indegree of their neighbors. If all courses are processed, there is no cycle.

## Why It Works
A valid schedule exists iff the prerequisite graph is acyclic. Kahn's algorithm removes nodes with no incoming edges; if a cycle exists, some nodes will never reach indegree 0. Therefore, processing all courses implies feasibility, and failing to do so implies a cycle.

## Complexity
- Time: `O(V + E)`
- Space: `O(V + E)`

## Reference Implementation (Python)
```py
class Solution:
    def canFinish(self, numCourses: int, prerequisites: List[List[int]]) -> bool:
        graph = [[] for _ in range(numCourses)]
        indeg = [0] * numCourses
        for course, pre in prerequisites:
            graph[pre].append(course)
            indeg[course] += 1

        queue = deque([i for i in range(numCourses) if indeg[i] == 0])
        taken = 0
        while queue:
            node = queue.popleft()
            taken += 1
            for nei in graph[node]:
                indeg[nei] -= 1
                if indeg[nei] == 0:
                    queue.append(nei)
        return taken == numCourses
```

<!-- darkinterview-footer -->
---

*This question is free on DarkInterview. [Practice it in the browser](https://darkinterview.com/collections/snapchat/questions/1a437cdf-f7e8-42d2-b999-3a7378e14603), and browse the full, regularly updated [Snapchat question bank](https://darkinterview.com/collections/snapchat).*
