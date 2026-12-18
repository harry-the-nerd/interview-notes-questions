# Count Element Frequencies in a Fixed-Range Array

Count how many times each value occurs in an array of unsigned 16-bit integers that arrives C-style, as a pointer to the first element and a length rather than a `std::vector`. A hash map gives a correct answer in a few lines. The substance of the question is what a hash table costs underneath, and how the fixed value range removes the need for one: with only 65536 possible values, a plain array of counters indexed by value does the job with no hashing at all. Expect to give several approaches and the time and memory of each.

## Problem Statement

The input holds `n` values, each from 0 to 65535. Produce, for every value, the number of times it occurs.

```cpp
// counts points to 65536 slots owned by the caller.
// On return, counts[v] is the number of times v occurs in data[0], ..., data[n - 1].
void count_frequencies(const std::uint16_t* data, std::size_t n, std::uint32_t* counts);
```

The Python version of the same contract is `count_frequencies(data)`, which takes a list of ints from 0 to 65535 and returns a list of 65536 counts. A helper `nonzero_counts(counts)` turns that table into `(value, count)` pairs for the values that occur, in increasing value order, for callers that only want the values present.

This page's choices for what the prompt leaves open: the result is a full table indexed by value, written into a caller-owned buffer of 32-bit counters, and the function clears the buffer itself. Agree on the output shape with the interviewer.

```text
data = [3, 1, 3, 65535, 0, 3], n = 6
counts[0] = 1, counts[1] = 1, counts[3] = 3, counts[65535] = 1, every other slot is 0
nonzero_counts(counts) = [(0, 1), (1, 1), (3, 3), (65535, 1)]

data = [42, 42, 42, 42, 42], n = 5
nonzero_counts(counts) = [(42, 5)]

data = [], n = 0 (data may be a null pointer)
every slot is 0, nonzero_counts(counts) = []
```

## Solution

Start with the hash map, explain what it costs, then move to the counting array. Sorting is a third approach worth comparing. Below, `k` is the number of distinct values in the input, so `k` is at most `min(n, 65536)`.

### Approach 1: Hash Map

Walk the array once and increment a map entry per element. In Python, `collections.Counter(data)` does exactly this in one call.

```python
def count_frequencies_hash(data):
    """Return a dict mapping each value that occurs to its count."""
    counts = {}
    for v in data:
        counts[v] = counts.get(v, 0) + 1
    return counts
```

```cpp
#include <cstddef>
#include <cstdint>
#include <unordered_map>

std::unordered_map<std::uint16_t, std::uint32_t> count_frequencies_hash(
        const std::uint16_t* data, std::size_t n) {
    std::unordered_map<std::uint16_t, std::uint32_t> counts;
    for (std::size_t i = 0; i < n; ++i) {
        ++counts[data[i]];  // operator[] inserts a zero count for a new key
    }
    return counts;
}
```

Expected time is O(n) and memory is O(k). The answer is correct, and for values from an unbounded range it is the right tool. Here it is not, for the reasons below.

### Why a Hash Table Is Not Ideal Here

`std::unordered_map` is a separately chained hash table: an array of buckets, where each bucket is a linked list of heap-allocated nodes. Every increment hashes the key, reduces the hash to a bucket index, and walks that bucket's chain to find the node.

- **Collisions.** Two keys that reduce to the same bucket share a chain, and a lookup walks the chain comparing keys. In the worst case every distinct key lands in one bucket, each lookup scans up to `k` nodes, and the whole count takes O(n * k). This is not only theoretical: libstdc++ hashes an integer to itself and takes it modulo the bucket count, so values that differ by a multiple of the bucket count always collide. With 16-bit keys and at least as many buckets as keys, one chain holds at most about 65536 / k keys, so the realistic worst case here is a few hundred nodes per increment (with 257 buckets, the 256 multiples of 257 below 65536 all share one), still a large slowdown.
- **Allocation and rehashing.** Each new key allocates a node. When the number of keys would exceed the bucket count times the maximum load factor (1.0 by default), the table allocates a larger bucket array and relinks every node. That is O(1) amortized but adds allocator calls and occasional long pauses.
- **Memory.** Each distinct key costs a node holding a next pointer, the key and the count, plus allocator bookkeeping, commonly 32 bytes or more on a 64-bit build, plus a pointer-sized bucket slot. The payload is 6 bytes. Once several thousand distinct values occur (about 6,500 at 40 bytes each), the map is larger than the full counting array below.
- **Cache behaviour.** Nodes are scattered across the heap, so each increment is a pointer chase and often a cache miss.

Calling `reserve(65536)` up front avoids rehashing, but then the bucket array alone is at least 65536 pointers, 512 KiB or more on a 64-bit build, which is already twice the size of a counting array that needs no hashing at all. Python's `dict` uses open addressing instead of chains, but it pays the same kinds of cost: a hash, a probe sequence, and a table that grows and rebuilds.

The key observation is that a hash function exists to squeeze a large key space into a small table. Here the key space is already small: a `uint16_t` has only 65536 possible values.

### Approach 2: Counting Array Indexed by Value

Allocate one counter per possible value and use the value itself as the index. The identity mapping sends every value to its own slot, so it is a perfect hash: no two values share a slot, every slot counts exactly one value, and there is nothing to compare, chain or rehash.

```cpp
#include <algorithm>
#include <cstddef>
#include <cstdint>
#include <vector>

constexpr std::size_t kNumValues = std::size_t{1} << 16;  // 65536 possible uint16_t values

// counts must point to kNumValues slots owned by the caller.
// On return, counts[v] is the number of times v occurs in data[0], ..., data[n - 1].
void count_frequencies(const std::uint16_t* data, std::size_t n, std::uint32_t* counts) {
    std::fill_n(counts, kNumValues, std::uint32_t{0});
    for (std::size_t i = 0; i < n; ++i) {
        ++counts[data[i]];  // data[i] is at most 65535, so the index is always in bounds
    }
}

// Convenience wrapper that owns the buffer. 256 KiB belongs on the heap, not in a stack frame.
std::vector<std::uint32_t> count_frequencies(const std::uint16_t* data, std::size_t n) {
    std::vector<std::uint32_t> counts(kNumValues);
    count_frequencies(data, n, counts.data());
    return counts;
}
```

```python
NUM_VALUES = 1 << 16  # a uint16 takes one of 65536 values, 0 through 65535

def count_frequencies(data):
    """Return a list of 65536 counts: counts[v] is how many times v occurs in data."""
    counts = [0] * NUM_VALUES
    for v in data:
        counts[v] += 1
    return counts

def nonzero_counts(counts):
    """Return (value, count) pairs for the values that occur, in increasing value order."""
    return [(v, c) for v, c in enumerate(counts) if c]
```

In C++ the counting loop reads one input element and increments one counter per step: no allocation, no hash, and no branch other than the loop test. The input is read sequentially, and the 256 KiB table of 32-bit counters fits in the L2 cache of most current CPUs, so the random increments stay cheap. This is as close to zero overhead as counting gets.

**Complexity.** Clearing the table is O(65536), counting is O(n), and `nonzero_counts` is another O(65536) scan, so the total is O(n + 65536). Memory is 65536 counters regardless of `n`: 256 KiB with 32-bit counters, 512 KiB with 64-bit ones. The 65536 term is a constant, and it dominates only when `n` is small.

**Pitfalls.**

- **Counter width.** A `uint32_t` counter overflows only if one value occurs 2^32 times, which needs at least 2^32 elements (8 GiB of input). If `n` can be that large, use `uint64_t` counters. Never use `uint16_t` counters: a value that occurs 65536 times wraps back to 0.
- **Clearing the buffer.** A caller-owned buffer may hold old counts or garbage. The function above clears it; if a caller clears it instead, document that.
- **Stack size.** `std::uint32_t counts[65536];` as a local variable puts 256 KiB on the stack, which is risky on threads with small stacks. Use a heap buffer or let the caller own it.
- **Loop index type.** Loop with `std::size_t`, not `int`. An `int` index overflows past 2^31 - 1 elements and mixes signed and unsigned in the comparison.
- **Signedness.** Direct indexing works because the element type is unsigned. A signed 16-bit input would need `counts[v + 32768]`. In Python, a negative value from -65536 to -1 silently counts into slot `65536 + v`, so validate the input if it is not trusted to be in range.
- **Many small calls.** If the function runs many times on short arrays, clearing 65536 slots each time costs more than the counting. Keep one zeroed buffer, drop the `std::fill_n` line from the function (the caller now guarantees a zeroed buffer), and after reading the result reset only the slots the input touched by walking `data` again and setting `counts[data[i]] = 0`.

### Approach 3: Sort, Then Count Runs

Sort a copy of the input; equal values become adjacent, and each run of equal values is one `(value, count)` pair. The input is a pointer to const, so sorting needs a copy (in C++, `std::vector<std::uint16_t> copy(data, data + n)` then `std::sort`). If the caller allows the input to be modified, sort in place and skip the copy.

```python
def count_frequencies_sorted(data):
    """Return (value, count) pairs in increasing value order by sorting a copy."""
    ordered = sorted(data)
    pairs = []
    i = 0
    while i < len(ordered):
        j = i
        while j < len(ordered) and ordered[j] == ordered[i]:
            j += 1
        pairs.append((ordered[i], j - i))  # ordered[i:j] is one run of equal values
        i = j
    return pairs
```

This takes O(n log n) time and O(n) memory for the copy. It loses to the counting array for 16-bit values, but it needs no memory proportional to the value range, so it is the fallback when values come from a huge range such as 64-bit integers and a hash map is unwanted. Note that a counting sort of 16-bit values is the counting array itself.

### Comparison

| Approach | Time | Extra memory (C++, 32-bit counts) | Output order |
| --- | --- | --- | --- |
| Hash map (`std::unordered_map`, `dict`) | O(n) expected, O(n * k) worst case | a heap node per distinct value plus a bucket array | arbitrary (`dict`: first occurrence) |
| Balanced tree (`std::map`) | O(n log k) | a heap node per distinct value | by value |
| Counting array | O(n + 65536) | 256 KiB, fixed | by value |
| Sort a copy, count runs | O(n log n) | O(n) for the copy | by value |

For a fixed range of 65536 values and inputs of any real size, the counting array is the best choice: no worst case, no per-key allocation, a fixed and small footprint, and ordered output for free.

## Testing

Cover the empty input, one value repeated many times, both ends of the range (0 and 65535), and random arrays checked against `collections.Counter`.

```python
import random
from collections import Counter

counts = count_frequencies([3, 1, 3, 65535, 0, 3])
assert (counts[0], counts[1], counts[3], counts[65535]) == (1, 1, 3, 1)
assert sum(counts) == 6
assert nonzero_counts(counts) == [(0, 1), (1, 1), (3, 3), (65535, 1)]
assert nonzero_counts(count_frequencies([42] * 5)) == [(42, 5)]
assert count_frequencies([]) == [0] * 65536

for _ in range(500):
    pool = [0, 1, 2, 65535, random.randrange(1 << 16)]
    data = [random.choice(pool) for _ in range(random.randrange(60))]
    expected = sorted(Counter(data).items())
    assert nonzero_counts(count_frequencies(data)) == expected
    assert sorted(count_frequencies_hash(data).items()) == expected
    assert count_frequencies_sorted(data) == expected
```

<!-- darkinterview-footer -->
---

*This question is free on DarkInterview. [Practice it in the browser](https://darkinterview.com/collections/waymo/questions/5e3eddde-00c2-46fb-9867-bfda16b2d1d7), and browse the full, regularly updated [Waymo question bank](https://darkinterview.com/collections/waymo).*
