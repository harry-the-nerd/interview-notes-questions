# Parallel Courses

**Difficulty:** Medium · **Reported in:** Netflix Phone Screen interviews · **Same as:** [LeetCode 1136](https://leetcode.com/problems/parallel-courses/)

## Problem

You are given an integer `n`, which indicates that there are `n` courses labeled from `1` to `n`. You are also given an array `relations` where `relations[i] = [prevCoursei, nextCoursei]`, representing a prerequisite relationship between course `prevCoursei` and course `nextCoursei`: course `prevCoursei` has to be taken before course `nextCoursei`.

In one semester, you can take **any number** of courses as long as you have finished all the prerequisites in the **previous** semester for the courses you are taking.

Return *the **minimum** number of semesters needed to take all courses*. If there is no way to take all the courses, return `-1`.

## Examples

### Example 1

**Input:**

```text
n = 3, relations = [[1,3],[2,3]]
```

**Output:**

```text
2
```

**Explanation:**

In the first semester, courses 1 and 2 are taken. In the second semester, course 3 is taken.

### Example 2

**Input:**

```text
n = 3, relations = [[1,2],[2,3],[3,1]]
```

**Output:**

```text
-1
```

**Explanation:**

No course can be taken because they are prerequisites of each other.

## Constraints

- `1 <= n <= 5000`
- `1 <= relations.length <= 5000`
- `relations[i].length == 2`
- `1 <= prevCoursei, nextCoursei <= n`
- `prevCoursei != nextCoursei`
- All the pairs `[prevCoursei, nextCoursei]` are **unique**.

## Approach
Run topological BFS (Kahn’s algorithm) with indegrees. Process all currently available courses as one semester layer, then unlock their dependents; count how many layers are needed.

## Why It Works
A course can be taken only after all prerequisites are completed, which is exactly represented by indegree zero. Layered BFS models semester-by-semester progression, and if not all nodes are processed, a cycle makes completion impossible.

## Complexity
- Time: `O(n + r)`
- Space: `O(n + r)`

## Reference Implementation (Python)
```py
class Solution:
    def minimumSemesters(self, n: int, relations: List[List[int]]) -> int:
        graph = defaultdict(list)
        indegree = [0] * (n + 1)

        for prev_course, next_course in relations:
            graph[prev_course].append(next_course)
            indegree[next_course] += 1

        queue = deque(course for course in range(1, n + 1) if indegree[course] == 0)

        semesters = 0
        taken = 0

        while queue:
            semesters += 1
            for _ in range(len(queue)):
                course = queue.popleft()
                taken += 1
                for nxt in graph[course]:
                    indegree[nxt] -= 1
                    if indegree[nxt] == 0:
                        queue.append(nxt)

        return semesters if taken == n else -1
```

<!-- darkinterview-footer -->
---

*This question is free on DarkInterview. [Practice it in the browser](https://darkinterview.com/collections/netflix/questions/b45881c5-e0bb-42f4-8144-3ba367b56f03), and browse the full, regularly updated [Netflix question bank](https://darkinterview.com/collections/netflix).*
