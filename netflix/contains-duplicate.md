# Contains Duplicate

**Difficulty:** Easy · **Reported in:** Netflix Phone Screen interviews · **Same as:** [LeetCode 217](https://leetcode.com/problems/contains-duplicate/)

## Problem

Given an integer array `nums`, return `true` if any value appears **more than once** in the array, otherwise return `false`.

## Examples

### Example 1

**Input:**

```text
nums = [1, 2, 3, 3]
```

**Output:**

```text
true
```

### Example 2

**Input:**

```text
nums = [1, 2, 3, 4]
```

**Output:**

```text
false
```

## Approach
Use a hash set to record numbers seen so far. Scan the array; if a number is already in the set, we can immediately return `true`. Otherwise add it and continue. This works for negatives and the single-element edge case because every value is treated the same way.

## Why It Works
The set is exactly the collection of elements that have appeared earlier in the scan. The first time any value appears twice, the second occurrence is detected by a membership check, so returning `true` is correct. If no membership check ever succeeds, all values are unique, so returning `false` is correct.

## Complexity
- Time: `O(n)`
- Space: `O(n)`

## Reference Implementation (Python)
```py
class Solution:
    def containsDuplicate(self, nums: List[int]) -> bool:
        seen = set()
        for num in nums:
            if num in seen:
                return True
            seen.add(num)
        return False
```

<!-- darkinterview-footer -->
---

*This question is free on DarkInterview. [Practice it in the browser](https://darkinterview.com/collections/netflix/questions/28ec3408-3925-46c4-b30a-40d5b041ecf5), and browse the full, regularly updated [Netflix question bank](https://darkinterview.com/collections/netflix).*
