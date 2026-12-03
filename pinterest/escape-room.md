# Escape Room

**Difficulty:** Medium · **Reported in:** Pinterest Phone Screen, Onsite interviews

## Problem

Design a data structure to simulate the state of an **Escape Room** quiz game.

There are `n` rooms numbered `0` to `n-1` and `m` people numbered `0` to `m-1`. All people start in room `0`.

Implement the `EscapeRoom` class:

* `EscapeRoom(int n, int m)` Initializes the game with `n` rooms and `m` people, all starting in room `0`.
* `void proceedToNextRoom(int personId)` Moves the person with id `personId` from their current room to the next room (current room + 1). If the person is already in the last room (`n-1`), stay in place. The mover becomes the **last arrival** in the destination room for tiebreaking purposes.
* `int getPeople(int roomNumber)` Returns the number of people currently in room `roomNumber`.
* `int[] getTop(int k)` Returns the ids of the top `k` people ranked by: **higher room ranks higher**; if two people are in the same room, the one who **arrived earlier** in that room ranks higher. If `k` exceeds the number of people, return all of them in ranked order.

The operations should satisfy:

* `proceedToNextRoom` in `O(1)` average time
* `getPeople` in `O(1)`
* `getTop(k)` in `O(N + k)` where `N` is the number of rooms

## Examples

### Example 1

**Input:**

```text
["EscapeRoom","proceedToNextRoom","proceedToNextRoom","proceedToNextRoom","proceedToNextRoom","getTop"]
[[5,3],[0],[1],[2],[0],[2]]
```

**Output:**

```text
[null,null,null,null,null,[0,1]]
```

**Explanation:**

Game has 5 rooms and 3 people, all in room 0.
- proceedToNextRoom(0): person 0 moves 0 -> 1
- proceedToNextRoom(1): person 1 moves 0 -> 1
- proceedToNextRoom(2): person 2 moves 0 -> 1
- proceedToNextRoom(0): person 0 moves 1 -> 2 (person 0 was first to enter room 1, now moves ahead)
- getTop(2) -> [0, 1]: person 0 is in room 2 (highest); room 1 has persons 1 and 2 — person 1 arrived earlier, so ranks ahead of person 2.

### Example 2

**Input:**

```text
["EscapeRoom","proceedToNextRoom","proceedToNextRoom","proceedToNextRoom","getPeople","getPeople","getPeople","getTop"]
[[5,5],[1],[2],[1],[0],[1],[2],[2]]
```

**Output:**

```text
[null,null,null,null,3,1,1,[1,2]]
```

**Explanation:**

5 people, 5 rooms. After move(1), move(2), move(1): room 0 has 3 people (0,3,4), room 1 has 1 person (2), room 2 has 1 person (1). Top 2 are persons 1 (room 2) and 2 (room 1).

## Constraints

- `1 <= n <= 10^4`
- `1 <= m <= 10^4`
- `0 <= personId < m`
- `0 <= roomNumber < n`
- `1 <= k <= m`
- At most `2 * 10^5` total calls to `proceedToNextRoom`, `getPeople`, and `getTop`
- `proceedToNextRoom` on a person in the last room is a no-op

## Approach
Keep three structures:

- `personRoom[p]` — current room of each person (array of length `m`).
- `roomCount[r]` — number of people in room `r` (array of length `n`).
- `roomBuckets[r]` — an **insertion-ordered** set of person ids currently in room `r`.

All people start in room `0`, so `roomBuckets[0]` is initialized with `0..m-1` in order and `roomCount[0]=m`.

**proceedToNextRoom(personId):** let `cur = personRoom[personId]`. If `cur` is the last room, do nothing. Otherwise delete `personId` from `roomBuckets[cur]` (`O(1)`), decrement `roomCount[cur]`, increment to `cur+1`, insert `personId` at the **end** of `roomBuckets[cur+1]` (`O(1)`), and update `personRoom[personId]`. The new arrival is last in the tiebreaker for the destination room.

**getPeople(roomNumber):** return `roomCount[roomNumber]`.

**getTop(k):** scan rooms from `n-1` down to `0`; for each room iterate its ordered bucket from front to back and collect ids until `k` are collected. This visits each room bucket once plus `k` ids: `O(N + k)`.

## Why It Works
Within a single room the ordered bucket preserves arrival order, so the "first-come ranks higher" tiebreaker is exactly the bucket's iteration order. Moving a person removes it from the old bucket and appends it to the new bucket's tail, which makes the mover the most recent arrival in the destination room. Ranking sorts by room descending and, within equal rooms, by arrival order — the reverse-room scan with in-order bucket traversal produces exactly that order without sorting. The count array gives `O(1)` occupancy queries, and the doubly-linked / ordered-set buckets give `O(1)` deletion and append.

## Complexity
- Time: ``proceedToNextRoom` O(1), `getPeople` O(1), `getTop(k)` O(N + k) where N is the number of rooms`
- Space: `O(n + m) for the per-person room array, per-room counts, and per-room ordered buckets`

## Reference Implementation (Python)
```py
from collections import OrderedDict

class EscapeRoom:

    def __init__(self, n: int, m: int):
        self.n = n
        self.m = m
        self.person_room = [0] * m
        self.room_count = [0] * n
        self.room_buckets = [OrderedDict() for _ in range(n)]
        self.room_count[0] = m
        for i in range(m):
            self.room_buckets[0][i] = True

    def proceedToNextRoom(self, personId: int) -> None:
        cur = self.person_room[personId]
        if cur >= self.n - 1:
            return
        del self.room_buckets[cur][personId]
        self.room_count[cur] -= 1
        nxt = cur + 1
        self.person_room[personId] = nxt
        self.room_buckets[nxt][personId] = True
        self.room_count[nxt] += 1

    def getPeople(self, roomNumber: int) -> int:
        return self.room_count[roomNumber]

    def getTop(self, k: int) -> list[int]:
        res: list[int] = []
        for r in range(self.n - 1, -1, -1):
            if len(res) >= k:
                break
            for pid in self.room_buckets[r].keys():
                res.append(pid)
                if len(res) == k:
                    break
        return res
```

<!-- darkinterview-footer -->
---

*This question is free on DarkInterview. [Practice it in the browser](https://darkinterview.com/collections/pinterest/questions/35fcda78-800b-4cf4-a9bf-8a13b7866197), and browse the full, regularly updated [Pinterest question bank](https://darkinterview.com/collections/pinterest).*
