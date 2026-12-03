# Minimum Reversal

**Difficulty:** Hard · **Reported in:** Uber Online Assessment interviews

## Problem

You are given a directed graph with `gNodes` nodes numbered from `1` to `gNodes` and `gNodes - 1` directed edges. The `i`th edge goes from `gFrom[i]` to `gTo[i]`.

The underlying undirected graph is guaranteed to form a tree.

Choose any node as the root. You may reverse directed edges so that after all reversals, every edge points away from the chosen root.

Return the minimum number of edge reversals needed over all possible root choices.

## Examples

### Example 1

**Input:**

```text
gNodes = 4, gFrom = [1, 2, 3], gTo = [4, 4, 4]
```

**Output:**

```text
2
```

**Explanation:**

Choosing node `2` as the root works best. Reverse edges `1 -> 4` and `3 -> 4` so every edge points away from node `2`.

### Example 2

**Input:**

```text
gNodes = 4, gFrom = [1, 1, 3], gTo = [2, 3, 4]
```

**Output:**

```text
0
```

**Explanation:**

If node `1` is the root, every edge already points away from it, so no reversal is needed.

### Example 3

**Input:**

```text
gNodes = 4, gFrom = [2, 2, 4], gTo = [1, 3, 3]
```

**Output:**

```text
1
```

**Explanation:**

Choosing node `2` as the root only requires reversing edge `4 -> 3` to `3 -> 4`.

## Constraints

- `1 <= gNodes <= 10^5`
- `gFrom.length == gTo.length == gNodes - 1`
- `1 <= gFrom[i], gTo[i] <= gNodes`
- `gFrom[i] != gTo[i]`
- The underlying undirected graph formed by the edges is a tree.

## Approach
Treat every directed edge `u -> v` as two undirected adjacency entries:

- from `u` to `v` with cost `0` because that direction already points away from `u`
- from `v` to `u` with cost `1` because that direction would need a reversal if traversed outward from `v`

First, root the tree at node `1` and walk it once to compute how many reversals are needed for that root.

Then reroot dynamically. If we move the root across one tree edge:

- if the original edge was `u -> v`, then changing the root from `u` to `v` makes that edge go the wrong way, so the answer increases by `1`
- if the original edge was `v -> u`, then that edge stops needing reversal, so the answer decreases by `1`

This gives every node's reversal count in linear time, and the minimum of those counts is the answer.

## Complexity
- Time: `O(gNodes)`
- Space: `O(gNodes)`

## Reference Implementation (Python)
```py
class Solution:
    def minimumReversals(self, gNodes: int, gFrom: List[int], gTo: List[int]) -> int:
        graph = [[] for _ in range(gNodes + 1)]

        for from_node, to_node in zip(gFrom, gTo):
            graph[from_node].append((to_node, 0))
            graph[to_node].append((from_node, 1))

        parent = [-1] * (gNodes + 1)
        edge_cost_from_parent = [0] * (gNodes + 1)
        order = [1]
        parent[1] = 0
        root_cost = 0

        index = 0
        while index < len(order):
            node = order[index]
            index += 1

            for nxt, cost in graph[node]:
                if nxt == parent[node]:
                    continue
                parent[nxt] = node
                edge_cost_from_parent[nxt] = cost
                root_cost += cost
                order.append(nxt)

        reversals = [0] * (gNodes + 1)
        reversals[1] = root_cost
        answer = root_cost

        for node in order:
            for nxt, cost in graph[node]:
                if nxt == parent[node]:
                    continue
                reversals[nxt] = reversals[node] + (1 if cost == 0 else -1)
                answer = min(answer, reversals[nxt])

        return answer
```

<!-- darkinterview-footer -->
---

*This question is free on DarkInterview. [Practice it in the browser](https://darkinterview.com/collections/uber/questions/84751d30-f2ce-4725-a11d-ea3c902d3051), and browse the full, regularly updated [Uber question bank](https://darkinterview.com/collections/uber).*
