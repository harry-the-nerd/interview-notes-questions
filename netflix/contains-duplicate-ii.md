# Contains Duplicate II

**Difficulty:** Easy · **Reported in:** Netflix Phone Screen interviews · **Same as:** [LeetCode 219](https://leetcode.com/problems/contains-duplicate-ii/)

## Problem

Given an integer array `nums` and an integer `k`, return `true` if there are two **distinct indices** `i` and `j` in the array such that `nums[i] == nums[j]` and `abs(i - j) <= k`.

## Examples

### Example 1

**Input:**

```text
nums = [1,2,3,1], k = 3
```

**Output:**

```text
true
```

### Example 2

**Input:**

```text
nums = [1,0,1,1], k = 1
```

**Output:**

```text
true
```

### Example 3

**Input:**

```text
nums = [1,2,3,1,2,3], k = 2
```

**Output:**

```text
false
```

## Constraints

- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `0 <= k <= 10^5`

## Approach
Track the most recent index of each value while scanning left to right. For each number, if it appeared before and the index gap is at most `k`, we can immediately return `true`. Otherwise update its latest index and continue.

## Why It Works
At index `i`, the saved index for each value is the nearest previous occurrence. If `nums[i]` has a stored index `j` with `i - j <= k`, the required pair exists. If no such match appears by the end, no valid pair exists.

## Complexity
- Time: `O(n)`
- Space: `O(n)`

## Reference Implementation (Python)
```py
class Solution:
    def containsNearbyDuplicate(self, nums: List[int], k: int) -> bool:
        last_seen = {}
        for i, num in enumerate(nums):
            if num in last_seen and i - last_seen[num] <= k:
                return True
            last_seen[num] = i
        return False
```

<!-- darkinterview-footer -->
---

*This question is free on DarkInterview. [Practice it in the browser](https://darkinterview.com/collections/netflix/questions/7677fdd7-2432-48e9-b362-b0cb1d7db854), and browse the full, regularly updated [Netflix question bank](https://darkinterview.com/collections/netflix).*
