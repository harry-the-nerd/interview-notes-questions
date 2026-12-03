# Minimum Remove to Make Valid Parentheses

**Difficulty:** Medium · **Reported in:** Meta Phone, Onsite interviews · **Same as:** [LeetCode 1249](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses/)

## Problem

Given a string `s` of `(`, `)` and lowercase English letters, remove the minimum number of parentheses (`(` or `)`, at any positions) so that the resulting parentheses string is valid, and return any valid result.

A parentheses string is valid if and only if it is the empty string, contains only lowercase letters, or it can be written as `AB` (`A` concatenated with `B`) or `(A)` where `A` and `B` are valid strings.

## Examples

### Example 1

**Input:**

```text
s = "lee(t(c)o)de)"
```

**Output:**

```text
"lee(t(c)o)de"
```

**Explanation:**

"lee(t(co)de)" and "lee(t(c)ode)" are also accepted.

### Example 2

**Input:**

```text
s = "a)b(c)d"
```

**Output:**

```text
"ab(c)d"
```

### Example 3

**Input:**

```text
s = "))(("
```

**Output:**

```text
""
```

**Explanation:**

An empty string is also valid.

## Constraints

- `1 <= s.length <= 10^5`
- `s[i]` is either `(`, `)`, or a lowercase English letter.

## Approach
Scan left to right and push the index of every `(` onto a stack. When a `)` arrives, pop a matching `(` if one is available; otherwise the `)` is unmatched, so mark it for removal. After the scan, every index still on the stack is an unmatched `(`, so mark those for removal too. Build the answer from the characters that were not marked.

## Why It Works
A parentheses string is invalid only because of unmatched brackets. The single left-to-right pass identifies exactly the unmatched closers (a `)` with no open bracket available at that moment) and the unmatched openers (whatever is left on the stack). Removing precisely those characters makes the string valid, and since each one had to go, the count removed is minimal.

## Complexity
- Time: `O(n)`
- Space: `O(n)`

## Reference Implementation (Python)
```py
class Solution:
    def minRemoveToMakeValid(self, s: str) -> str:
        chars = list(s)
        open_indices = []

        for i, ch in enumerate(chars):
            if ch == '(':
                open_indices.append(i)
            elif ch == ')':
                if open_indices:
                    open_indices.pop()
                else:
                    chars[i] = ''

        for index in open_indices:
            chars[index] = ''

        return ''.join(chars)
```

<!-- darkinterview-footer -->
---

*This question is free on DarkInterview. [Practice it in the browser](https://darkinterview.com/collections/meta/questions/962539cc-d059-41b9-b4c9-168b90f289ff), and browse the full, regularly updated [Meta question bank](https://darkinterview.com/collections/meta).*
