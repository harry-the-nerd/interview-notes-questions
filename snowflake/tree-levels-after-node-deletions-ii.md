# Tree Levels After Node Deletions II

**Difficulty:** Hard · **Reported in:** Snowflake Phone Screen, Onsite interviews

## Problem

You are given the `root` of a binary tree where each node value is a unique node ID, and an integer `targetHeight`.

Deletion rule:

* When a node is deleted, it is removed and its existing children are promoted upward to the deleted node's parent level.
* If multiple deleted nodes appear on a path, keep promoting descendants upward until they connect to the nearest non-deleted ancestor (or become a root if none exists).

After deletions, the result may be a forest. Define final height as the maximum number of levels among all remaining trees (`0` if all nodes are deleted).

Return the **minimum** number of nodes you must delete so that final height is **less than or equal to** `targetHeight`.

## Examples

### Example 1

**Input:**

```text
root = [1,2,3], targetHeight = 1
```

**Output:**

```text
1
```

**Explanation:**

Delete node `1`, then nodes `2` and `3` become roots and final height is 1.

### Example 2

**Input:**

```text
root = [1,2,3,4,5], targetHeight = 2
```

**Output:**

```text
1
```

**Explanation:**

Deleting node `2` (or `1`) is enough to make final height at most 2.

## Constraints

- `1 <= Number of nodes <= 15`
- `-10^4 <= Node.val <= 10^4`
- `Node.val` values are unique.
- `0 <= targetHeight <= Number of nodes`

## Approach
Use memoized DFS on state `(node, depth)`, choosing the minimum between deleting the node (children stay at same depth) and keeping it (children go to `depth + 1`).

## Complexity
- Time: O(n^2)
- Space: O(n^2)

## Reference Implementation (Python)
```py
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def minDeletionsForHeight(self, root: Optional[TreeNode], targetHeight: int) -> int:
        memo = {}

        def dfs(node: Optional[TreeNode], depth: int) -> int:
            if node is None:
                return 0

            key = (id(node), depth)
            if key in memo:
                return memo[key]

            delete_cost = 1 + dfs(node.left, depth) + dfs(node.right, depth)

            keep_cost = float('inf')
            if depth < targetHeight:
                keep_cost = dfs(node.left, depth + 1) + dfs(node.right, depth + 1)

            answer = min(delete_cost, keep_cost)
            memo[key] = answer
            return answer

        return dfs(root, 0)
```

<!-- darkinterview-footer -->
---

*This question is free on DarkInterview. [Practice it in the browser](https://darkinterview.com/collections/snowflake/questions/b01ca775-250e-4fe7-903c-5a2839142dfb), and browse the full, regularly updated [Snowflake question bank](https://darkinterview.com/collections/snowflake).*
