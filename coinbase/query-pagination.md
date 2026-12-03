# Query Pagination

## Problem Overview

Design and implement a **transaction query system** with filtering and cursor-based pagination. You are given a dataset of financial transactions and need to build an interface that supports filtering by multiple fields and paginating through results efficiently.

A key aspect of this problem is that the interviewer does **not** prescribe what methods to create or what their signatures should be. You need to design a clean, usable API yourself.

For simplicity, we'll work with an in-memory dataset, but you should consider how your design would translate to a real database-backed implementation.

### Sample Dataset

```python
transactions = [
    {"time": 1,  "id": 11, "user_id": 1, "currency": 1, "amount": 10},
    {"time": 2,  "id": 12, "user_id": 1, "currency": 3, "amount": 11},
    {"time": 3,  "id": 13, "user_id": 2, "currency": 2, "amount": -10},
    {"time": 4,  "id": 14, "user_id": 2, "currency": 2, "amount": 12},
    {"time": 5,  "id": 15, "user_id": 1, "currency": 1, "amount": 10},
    {"time": 6,  "id": 16, "user_id": 1, "currency": 2, "amount": 13},
    {"time": 7,  "id": 17, "user_id": 1, "currency": 2, "amount": 13},
    {"time": 8,  "id": 18, "user_id": 1, "currency": 2, "amount": 10},
    {"time": 9,  "id": 19, "user_id": 1, "currency": 1, "amount": 15},
    {"time": 10, "id": 20, "user_id": 1, "currency": 1, "amount": 15},
    {"time": 10, "id": 21, "user_id": 1, "currency": 1, "amount": 16},
    {"time": 11, "id": 22, "user_id": 1, "currency": 1, "amount": 5},
    {"time": 11, "id": 23, "user_id": 1, "currency": 2, "amount": 5},
    {"time": 12, "id": 24, "user_id": 1, "currency": 2, "amount": 6},
    {"time": 13, "id": 25, "user_id": 1, "currency": 1, "amount": 10},
]
```

## Part 1: Filtering

### Problem Statement

Build a transaction query system that allows filtering by any combination of the following fields:

- **Time range**: Filter transactions within a `[start_time, end_time]` range (inclusive)
- **User ID**: Filter transactions belonging to a specific user
- **Currency**: Filter transactions for a specific currency
- **Amount range**: Filter transactions within a `[min_amount, max_amount]` range (inclusive)

Design the interface so that filters can be set independently and combined. The caller should be able to set one or more filters, then execute the query to get matching results.

### Design Considerations

Think about:
1. How should filters be configured — individual setter methods, a builder pattern, or constructor parameters?
2. How should the query be executed — a separate `execute()` method, or does setting filters immediately return results?
3. Should filters be reusable and modifiable after creation?

### Example Usage

```python
query = TransactionQuery(transactions)

# Filter by user
query.set_user_id(1)
results = query.execute()
# Returns all transactions where user_id == 1

# Filter by time range and currency
query = TransactionQuery(transactions)
query.set_time_range(5, 10)
query.set_currency(1)
results = query.execute()
# Returns transactions where 5 <= time <= 10 AND currency == 1
# -> [{"time": 5, "id": 15, ...}, {"time": 9, "id": 19, ...},
#     {"time": 10, "id": 20, ...}, {"time": 10, "id": 21, ...}]
```

---

### Part 1 Solution

```python
class TransactionQuery:
    def __init__(self, transactions: list):
        self.transactions = transactions
        self.filters = {}

    def set_user_id(self, user_id: int) -> 'TransactionQuery':
        """Filter by user ID."""
        self.filters['user_id'] = user_id
        return self

    def set_currency(self, currency: int) -> 'TransactionQuery':
        """Filter by currency."""
        self.filters['currency'] = currency
        return self

    def set_time_range(self, start: int, end: int) -> 'TransactionQuery':
        """Filter by time range [start, end] inclusive."""
        self.filters['time_start'] = start
        self.filters['time_end'] = end
        return self

    def set_amount_range(self, min_amt: float, max_amt: float) -> 'TransactionQuery':
        """Filter by amount range [min, max] inclusive."""
        self.filters['amount_min'] = min_amt
        self.filters['amount_max'] = max_amt
        return self

    def _matches(self, txn: dict) -> bool:
        """Check if a transaction passes all active filters."""
        if 'user_id' in self.filters and txn['user_id'] != self.filters['user_id']:
            return False
        if 'currency' in self.filters and txn['currency'] != self.filters['currency']:
            return False
        if 'time_start' in self.filters and txn['time'] < self.filters['time_start']:
            return False
        if 'time_end' in self.filters and txn['time'] > self.filters['time_end']:
            return False
        if 'amount_min' in self.filters and txn['amount'] < self.filters['amount_min']:
            return False
        if 'amount_max' in self.filters and txn['amount'] > self.filters['amount_max']:
            return False
        return True

    def execute(self) -> list:
        """Execute the query and return matching transactions."""
        return [txn for txn in self.transactions if self._matches(txn)]
```

**Design Notes:**

- **Setter methods with method chaining** — Each setter returns `self`, allowing chaining: `query.set_user_id(1).set_currency(2).execute()`
- **Filters stored as a dict** — Simple and extensible. Adding a new filter field only requires a new setter and one line in `_matches()`
- **Database translation** — In a real system, each filter would map to a SQL `WHERE` clause. The in-memory loop corresponds to a full table scan; with a database, you'd use indexes on `user_id`, `time`, `currency`, etc.

**Complexity:**

| Operation | Time | Space |
| --------- | ---- | ----- |
| `set_*`   | O(1) | O(1)  |
| `execute`  | O(N) | O(R)  |

Where N = total transactions, R = number of matching results.

## Part 2: Cursor-Based Pagination

### Problem Statement

> **Interviewer**: "Now add pagination support. Given a page size, the caller should be able to iterate through filtered results one page at a time using cursor-based pagination."

Extend the query system to support pagination. After setting filters and a page size, the caller should be able to:
1. Fetch the first page of results
2. Fetch subsequent pages using a cursor returned from the previous call
3. Know when there are no more results

The cursor should be opaque to the caller — they pass back whatever cursor value they received to get the next page.

### Design Considerations

1. **Cursor representation**: What should the cursor encode? An offset? A last-seen ID?
2. **Stability**: If the underlying data doesn't change, paginating from cursor 0 through the end should return every matching row exactly once
3. **Direction**: Should the caller be able to paginate backward as well as forward?

### Example Usage

```python
query = TransactionQuery(transactions)
query.set_user_id(1)
query.set_page_size(3)

# First page
page1 = query.fetch_page()
# page1.data -> first 3 matching transactions
# page1.next_cursor -> cursor to fetch the next page

# Second page
page2 = query.fetch_page(cursor=page1.next_cursor)
# page2.data -> next 3 matching transactions
# page2.next_cursor -> cursor for page 3 (or None if no more results)

# Iterate through all pages
cursor = 0
while cursor is not None:
    page = query.fetch_page(cursor=cursor)
    print(page.data)
    cursor = page.next_cursor
```

---

### Part 2 Solution

```python
class Page:
    def __init__(self, data: list, next_cursor: int = None, prev_cursor: int = None):
        self.data = data
        self.next_cursor = next_cursor
        self.prev_cursor = prev_cursor

class TransactionQuery:
    def __init__(self, transactions: list):
        self.transactions = transactions
        self.filters = {}
        self.page_size = None

    def set_user_id(self, user_id: int) -> 'TransactionQuery':
        self.filters['user_id'] = user_id
        return self

    def set_currency(self, currency: int) -> 'TransactionQuery':
        self.filters['currency'] = currency
        return self

    def set_time_range(self, start: int, end: int) -> 'TransactionQuery':
        self.filters['time_start'] = start
        self.filters['time_end'] = end
        return self

    def set_amount_range(self, min_amt: float, max_amt: float) -> 'TransactionQuery':
        self.filters['amount_min'] = min_amt
        self.filters['amount_max'] = max_amt
        return self

    def set_page_size(self, size: int) -> 'TransactionQuery':
        self.page_size = size
        return self

    def _matches(self, txn: dict) -> bool:
        if 'user_id' in self.filters and txn['user_id'] != self.filters['user_id']:
            return False
        if 'currency' in self.filters and txn['currency'] != self.filters['currency']:
            return False
        if 'time_start' in self.filters and txn['time'] < self.filters['time_start']:
            return False
        if 'time_end' in self.filters and txn['time'] > self.filters['time_end']:
            return False
        if 'amount_min' in self.filters and txn['amount'] < self.filters['amount_min']:
            return False
        if 'amount_max' in self.filters and txn['amount'] > self.filters['amount_max']:
            return False
        return True

    def execute(self) -> list:
        """Execute the query and return all matching transactions (no pagination)."""
        return [txn for txn in self.transactions if self._matches(txn)]

    def fetch_page(self, cursor: int = 0) -> Page:
        """
        Fetch a single page of filtered results.

        Args:
            cursor: The starting offset into filtered results (default 0).

        Returns:
            A Page object with:
              - data: list of transactions for this page
              - next_cursor: cursor for the next page, or None if this is the last page
              - prev_cursor: cursor for the previous page, or None if this is the first page
        """
        if self.page_size is None:
            raise ValueError("Page size must be set before fetching pages")

        # Collect matching transactions starting from the cursor offset
        matched = []
        skipped = 0
        remaining_after = False

        for txn in self.transactions:
            if not self._matches(txn):
                continue
            if skipped < cursor:
                skipped += 1
                continue
            if len(matched) < self.page_size:
                matched.append(txn)
            else:
                remaining_after = True
                break

        next_cursor = cursor + len(matched) if remaining_after else None
        prev_cursor = cursor - self.page_size if cursor > 0 else None
        if prev_cursor is not None and prev_cursor < 0:
            prev_cursor = 0

        return Page(data=matched, next_cursor=next_cursor, prev_cursor=prev_cursor)
```

### Example Walkthrough

```python
transactions = [
    {"time": 1,  "id": 11, "user_id": 1, "currency": 1, "amount": 10},
    {"time": 2,  "id": 12, "user_id": 1, "currency": 3, "amount": 11},
    {"time": 3,  "id": 13, "user_id": 2, "currency": 2, "amount": -10},
    {"time": 4,  "id": 14, "user_id": 2, "currency": 2, "amount": 12},
    {"time": 5,  "id": 15, "user_id": 1, "currency": 1, "amount": 10},
    {"time": 6,  "id": 16, "user_id": 1, "currency": 2, "amount": 13},
    {"time": 7,  "id": 17, "user_id": 1, "currency": 2, "amount": 13},
    {"time": 8,  "id": 18, "user_id": 1, "currency": 2, "amount": 10},
    {"time": 9,  "id": 19, "user_id": 1, "currency": 1, "amount": 15},
    {"time": 10, "id": 20, "user_id": 1, "currency": 1, "amount": 15},
    {"time": 10, "id": 21, "user_id": 1, "currency": 1, "amount": 16},
    {"time": 11, "id": 22, "user_id": 1, "currency": 1, "amount": 5},
    {"time": 11, "id": 23, "user_id": 1, "currency": 2, "amount": 5},
    {"time": 12, "id": 24, "user_id": 1, "currency": 2, "amount": 6},
    {"time": 13, "id": 25, "user_id": 1, "currency": 1, "amount": 10},
]

query = TransactionQuery(transactions)
query.set_user_id(1).set_currency(1).set_page_size(3)

# Page 1 (cursor=0)
page = query.fetch_page()
# data: [id=11 (time=1), id=15 (time=5), id=19 (time=9)]
# next_cursor: 3, prev_cursor: None

# Page 2 (cursor=3)
page = query.fetch_page(cursor=3)
# data: [id=20 (time=10), id=21 (time=10), id=22 (time=11)]
# next_cursor: 6, prev_cursor: 0

# Page 3 (cursor=6)
page = query.fetch_page(cursor=6)
# data: [id=25 (time=13)]
# next_cursor: None, prev_cursor: 3

# Iterate all pages from the beginning
cursor = 0
while cursor is not None:
    page = query.fetch_page(cursor=cursor)
    for txn in page.data:
        print(f"  id={txn['id']}, time={txn['time']}, amount={txn['amount']}")
    cursor = page.next_cursor
```

**Design Notes:**

- **Offset-based cursor** — The cursor is an integer representing how many matching rows to skip. This is simple and supports both forward and backward pagination
- **Opaque cursor** — The caller treats it as a token. In a production system, the cursor could encode a last-seen `id` or `time` value for keyset pagination, which is more efficient than offset-based
- **Efficient scanning** — The `fetch_page` method streams through transactions and stops as soon as a full page is collected, avoiding materializing all filtered results. This mirrors how a database would use `LIMIT` and `OFFSET`
- **Backward pagination** — `prev_cursor` is computed from the current cursor position. The caller can paginate both forward and backward

**Offset vs. Keyset Pagination:**

| Approach | Pros | Cons |
| -------- | ---- | ---- |
| Offset (used here) | Simple, supports jumping to any page | O(cursor) skip cost, unstable if rows are inserted/deleted |
| Keyset (`WHERE id > last_id`) | O(1) seek with index, stable under inserts | Cannot jump to arbitrary page, requires a unique ordered column |

In a database-backed system, keyset pagination (using `WHERE id > :last_seen_id ORDER BY id LIMIT :page_size`) is preferred because the database can seek directly to the cursor position using an index, rather than scanning and skipping rows.

**Complexity:**

| Operation    | Time           | Space |
| ------------ | -------------- | ----- |
| `fetch_page` | O(cursor + P)  | O(P)  |

Where P = page size. The O(cursor) cost comes from skipping already-seen rows. With keyset pagination and a database index, this would be O(P).

## Follow-Up Discussion Topics

### Discussed in Interviews

1. **Offset vs. keyset pagination**: What are the trade-offs? When would you choose one over the other?
   - Offset is simpler but degrades as the cursor grows (must skip rows)
   - Keyset is more efficient but requires a unique sortable column and doesn't support arbitrary page jumps

2. **Cursor stability**: What happens if transactions are inserted or deleted between page fetches?
   - Offset-based: may skip or duplicate rows
   - Keyset-based: stable — always returns rows after the last-seen key

3. **Bidirectional pagination**: How would you support "previous page"?
   - Offset: subtract page size from cursor
   - Keyset: reverse the sort order and comparison (`WHERE id < :cursor ORDER BY id DESC`)

4. **Database optimization**: How would filters translate to SQL?
   - Each filter becomes a `WHERE` clause
   - Composite indexes on frequently combined filters (e.g., `(user_id, time)`)
   - The database query planner chooses the best index

5. **Scalability**: What if the transaction table has billions of rows?
   - Sharding by `user_id` for user-specific queries
   - Time-based partitioning for range queries
   - Caching frequently accessed pages

## Complexity Summary

| Operation    | Time (In-Memory) | Time (DB + Index) | Space |
| ------------ | ---------------- | ----------------- | ----- |
| `set_*`      | O(1)             | O(1)              | O(1)  |
| `execute`    | O(N)             | O(log N + R)      | O(R)  |
| `fetch_page` | O(cursor + P)    | O(log N + P)      | O(P)  |

Where N = total transactions, R = matching results, P = page size.

<!-- darkinterview-footer -->
---

*This question is free on DarkInterview. [Practice it in the browser](https://darkinterview.com/collections/coinbase/questions/d6f19687-e381-4445-b9b0-d1a5b0ee8ea1), and browse the full, regularly updated [Coinbase question bank](https://darkinterview.com/collections/coinbase).*
