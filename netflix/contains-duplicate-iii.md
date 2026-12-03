# Contains Duplicate III

**Difficulty:** Hard · **Reported in:** Netflix Phone Screen interviews · **Same as:** [LeetCode 220](https://leetcode.com/problems/contains-duplicate-iii/)

## Problem

You are given an integer array `nums` and two integers `indexDiff` and `valueDiff`.

Find a pair of indices `(i, j)` such that:

- `i ≠ j`,
- `abs(i - j) ≤ indexDiff`,
- `abs(nums[i] - nums[j]) ≤ valueDiff`, and

return `true` if such pair exists or `false` otherwise.

## Examples

### Example 1

**Input:**

```text
nums = [1,2,3,1], indexDiff = 3, valueDiff = 0
```

**Output:**

```text
true
```

**Explanation:**

We can choose (i, j) = (0, 3). We satisfy the three conditions: i ≠ j → 0 ≠ 3. abs(i - j) ≤ indexDiff → abs(0 - 3) ≤ 3. abs(nums[i] - nums[j]) ≤ valueDiff → abs(1 - 1) ≤ 0.

### Example 2

**Input:**

```text
nums = [1,5,9,1,5,9], indexDiff = 2, valueDiff = 3
```

**Output:**

```text
false
```

**Explanation:**

After trying all the possible pairs (i, j), we cannot satisfy the three conditions, so we return false.

## Constraints

- `2 ≤ nums.length ≤ 10^5`
- `-10^9 ≤ nums[i] ≤ 10^9`
- `1 ≤ indexDiff ≤ nums.length`
- `0 ≤ valueDiff ≤ 10^9`

## Approach
Use bucketization with width `valueDiff + 1` so any two values in the same bucket differ by at most `valueDiff`. Maintain buckets only for the last `indexDiff` elements (sliding window), and check current, left, and right buckets for a valid match.

## Why It Works
If two numbers satisfy `abs(nums[i] - nums[j]) <= valueDiff`, they must fall in the same bucket or adjacent buckets under this bucket size. Restricting buckets to the latest `indexDiff` indices enforces the index-distance condition, so any detected match satisfies both constraints.

## Complexity
- Time: `O(n)`
- Space: `O(min(n, indexDiff))`

## Reference Implementation (Python)
```py
class Solution:
    def containsNearbyAlmostDuplicate(self, nums: List[int], indexDiff: int, valueDiff: int) -> bool:
        if valueDiff < 0:
            return False

        bucket_size = valueDiff + 1
        buckets = {}

        for i, num in enumerate(nums):
            bucket_id = num // bucket_size

            if bucket_id in buckets:
                return True

            left = bucket_id - 1
            right = bucket_id + 1

            if left in buckets and abs(num - buckets[left]) <= valueDiff:
                return True
            if right in buckets and abs(num - buckets[right]) <= valueDiff:
                return True

            buckets[bucket_id] = num

            if i >= indexDiff:
                old_num = nums[i - indexDiff]
                old_bucket_id = old_num // bucket_size
                del buckets[old_bucket_id]

        return False
```

<!-- darkinterview-footer -->
---

*This question is free on DarkInterview. [Practice it in the browser](https://darkinterview.com/collections/netflix/questions/b77dc598-0fba-44c3-beeb-5051de7e7ee0), and browse the full, regularly updated [Netflix question bank](https://darkinterview.com/collections/netflix).*
