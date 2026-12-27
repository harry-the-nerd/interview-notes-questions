# Merge N-ary Trees by Key

You are given two rooted n-ary trees in which every node carries a key, and you combine them into one tree. Only nodes with the same key can merge. Part 1 is the merge itself, a depth-first search with a hash map at each node. Part 2 serializes an n-ary tree to a string and reads it back. Part 3 lets several threads merge into one shared tree while others read it.

## Part 1: Merge Two Trees

### Problem Statement

Implement `merge_trees(first, second)`, which returns the root of the merged tree. The class below is a practice version; use the names in the signatures you are given.

```python
from dataclasses import dataclass, field


@dataclass
class Node:
    key: str
    children: list["Node"] = field(default_factory=list)
```

The fixed rule is that two nodes can merge only if their keys are equal. This page applies it position by position:

- The two roots are compared first. If their keys match, they become one node.
- When two nodes merge, their child lists are matched **by key, not by index**. Two children with the same key merge in the same way, all the way down.
- A child that exists on only one side is kept, together with its whole subtree.

```text
first          second         merged

a              a              a
+-- b          +-- c          +-- b
|   +-- d      |   +-- d      |   +-- d
+-- c          +-- b          |   +-- e
               |   +-- e      +-- c
               +-- f          |   +-- d
                              +-- f
```

The example contains two traps. `b` is the first child on the left and the second child on the right, so pairing children by index would compare `b` with `c`. And `d` appears under `b` in one tree and under `c` in the other: the keys are equal, but the parents are different nodes, so the result keeps both.

The remaining corner cases need a rule before you write code. These are this page's choices; agree on yours with the interviewer.

| Case | Rule on this page |
| --- | --- |
| Both trees are empty | Return `None` |
| One tree is empty | Return a copy of the other |
| Root keys differ | Raise `ValueError`, because no pair of nodes can merge. Common alternatives are to return `None` or a forest, `[first, second]` |
| Repeated keys among siblings | Sibling keys are unique within each input tree |
| Order of children | Children of `first` in their order, then the children found only in `second` in theirs |
| Ownership | The inputs are not modified, and the result shares no nodes with them |

```text
merge_trees(None, None)                                    # None
merge_trees(None, Node("a", [Node("b")]))                  # Node("a", [Node("b")])
merge_trees(Node("a", [Node("b")]), Node("a", [Node("c")]))  # Node("a", [Node("b"), Node("c")])
merge_trees(Node("a"), Node("b"))                          # raises ValueError
```

### Solution

**Build each output node from a group of input nodes.** A group is the list of input nodes that belong at one position of the result. It starts as the two roots. To process a group, walk over the children of all its nodes and collect them in a hash map from key to list of children. Each list in the map is the group for one child of the output node, so recurse on it.

This one step covers every case. A group of two nodes is a merge. A group of one node is a subtree that exists on one side only, and processing it copies that subtree. Python dictionaries keep insertion order, so the children come out in the order the rules ask for.

```python
def merge_group(nodes):
    """Build one new node from input nodes that share a position and a key."""
    groups = {}  # child key -> the children that merge into one node
    for node in nodes:
        for child in node.children:
            groups.setdefault(child.key, []).append(child)
    return Node(nodes[0].key, [merge_group(group) for group in groups.values()])


def merge_trees(first, second):
    roots = [root for root in (first, second) if root is not None]
    if not roots:
        return None
    if len(roots) == 2 and first.key != second.key:
        raise ValueError("cannot merge trees whose root keys differ")
    return merge_group(roots)
```

**Why it is right.** Two input nodes land in the same group exactly when the keys on their paths from the root are the same. That holds for the roots, and each step down splits children by key within one parent group, so it holds at every level. Every input node is in exactly one group, and every group produces exactly one output node. Nothing is dropped, and nothing merges across different parents.

**Complexity.** Let $n$ and $m$ be the sizes of the two trees. Each node is placed in a group once and has its child list scanned once, so the time is $O(n + m)$ expected, counting a key hash as constant time. The output and the groups take $O(n + m)$ space, plus one level of recursion per level of the merged tree. Searching the other child list for every child, instead of using the hash map, costs the product of the two list lengths at each merged pair.

**Pitfalls.**

- Attaching a one-sided subtree directly to the result, without copying it, makes the result share nodes with an input. A later change to one then shows up in the other. If nodes are never modified after they are built, sharing is safe and saves the copying; Part 3 relies on this.
- The usual two-map version, `{child.key: child}` for each side, silently drops a node when a sibling key repeats. The grouping code above does not lose it: repeated siblings fold into one node. If they must stay separate and pair up by occurrence (first `x` with first `x`, second with second), change the dictionary key from `child.key` to `(child.key, i)`, where `i` is the number of earlier siblings with that key under the same parent.
- If nodes also carry a value, `merge_group` is the one place to combine values, and it needs a stated rule such as "the second tree wins" or "add them".

**Deep trees.** Python stops at about 1,000 nested calls by default, so a tree that is a long chain breaks the recursive version. The version below keeps the same name and the same result, and uses an explicit stack. It creates each output node before its children are known, then fills in the child list when the group is popped.

```python
def merge_group(nodes):
    """Build one new node from input nodes that share a position and a key."""
    root = Node(nodes[0].key)
    stack = [(root, nodes)]  # (output node, the input nodes it is built from)
    while stack:
        merged, sources = stack.pop()
        groups = {}
        for source in sources:
            for child in source.children:
                groups.setdefault(child.key, []).append(child)
        for group in groups.values():
            merged_child = Node(group[0].key)
            merged.children.append(merged_child)
            stack.append((merged_child, group))
    return root
```

## Part 2: Serialize the N-ary Tree

### Problem Statement

Implement `serialize(root)`, which turns a tree into a string, and `deserialize(data)`, which rebuilds the tree from that string. The rebuilt tree must have the same keys, the same shape and the same child order. Two inputs deserve care: a key may be any string, including one that contains the format's own punctuation, and the tree may be empty.

The format is this page's choice. Each node is written as `<child count>,<key length>:<key>`, nodes appear in preorder, and the empty tree is the empty string. The merged tree from Part 1 becomes:

```text
3,1:a2,1:b0,1:d0,1:e1,1:c0,1:d0,1:f
```

Split into nodes, that is `3,1:a`, `2,1:b`, `0,1:d`, `0,1:e`, `1,1:c`, `0,1:d`, `0,1:f`.

```text
serialize(None)                       # ""
serialize(Node("a", [Node("b")]))     # "1,1:a0,1:b"
serialize(Node("x,1:y", [Node("")]))  # "1,5:x,1:y0,0:"
```

### Solution

**Why the child count is needed.** Preorder keys alone are ambiguous: the chain `a`, `b`, `c` and a root `a` with children `b` and `c` both read `a b c`. A binary tree can mark its missing children, but an n-ary node has no fixed number of slots to mark. Writing the number of children next to each key tells the reader exactly where every subtree ends. An end marker after each node's last child would work too.

**Why the key length is needed.** With a plain separator, a key that contains the separator breaks the parse. With a length prefix, the reader never looks inside the key. It reads digits up to the comma, digits up to the colon, and then takes exactly that many characters. Both header fields are digits only, so the first comma and the first colon after the current position always belong to the header. Escaping the punctuation, or writing the flat list of keys and counts as a JSON array, solves the same problem.

**Reading it back without recursion.** Parse all the records first, then build nodes from the last record to the first. In reversed preorder, a node comes after all of its descendants, so its children are already built. They sit on top of a stack with the leftmost child uppermost, because the leftmost child's subtree was the most recent one finished. Pop as many as the child count says, and they arrive in left-to-right order.

```python
def serialize(root):
    if root is None:
        return ""
    parts = []
    stack = [root]
    while stack:
        node = stack.pop()
        parts.append(f"{len(node.children)},{len(node.key)}:{node.key}")
        stack.extend(reversed(node.children))  # the leftmost child pops first
    return "".join(parts)


def deserialize(data):
    """Rebuild a tree from a string produced by serialize."""
    records = []  # (key, child count) in preorder
    pos = 0
    while pos < len(data):
        comma = data.index(",", pos)
        colon = data.index(":", comma)
        end = colon + 1 + int(data[comma + 1:colon])
        records.append((data[colon + 1:end], int(data[pos:comma])))
        pos = end

    built = []  # finished subtrees waiting for a parent, leftmost on top
    for key, child_count in reversed(records):
        children = [built.pop() for _ in range(child_count)]
        built.append(Node(key, children))
    return built.pop() if built else None
```

**Complexity.** With $n$ nodes and $K$ characters across all keys, both directions take $O(n + K)$ time and space.

**Pitfall.** The length here counts characters of a Python string. If another program reads the encoded bytes, count bytes on both sides, because one non-ASCII character takes several bytes in UTF-8.

## Part 3: Handle Concurrent Merges

### Problem Statement

Several threads now work with one shared tree. Some merge new trees into it, and others read it, for example to serialize it. This page puts that behind a small class:

- `SharedTree(root=None)` starts from a copy of `root`.
- `merge(incoming)` merges a tree into the shared one and returns a version of the shared tree that contains it. Root keys that differ raise `ValueError` and change nothing.
- `snapshot()` returns the current version for reading.

Two guarantees matter. **No lost updates:** once `merge` returns, its nodes are in every later version. **No torn reads:** a reader sees the tree as it was between two merges, never half of one.

```text
shared = SharedTree(Node("a", [Node("b"), Node("c")]))
before = shared.snapshot()
after = shared.merge(Node("a", [Node("b", [Node("d")])]))

serialize(before)                                # "2,1:a0,1:b0,1:c"
serialize(after)                                 # "2,1:a1,1:b0,1:d0,1:c"
after.children[1] is before.children[1]          # True
shared.merge(Node("a", [Node("c")])) is after    # True
```

The old version is untouched by the merge, both versions share the unchanged node `c`, and a merge that adds nothing publishes nothing.

### Solution

**Option 1: one lock.** Merges change the tree in place, and every merge and every read holds the same mutex from start to finish. The lock must cover the whole traversal: a `snapshot()` that locks only while it returns the root hands out a tree that the next merge changes. This is correct and takes a few lines. Its cost is that a long traversal, such as serializing the whole tree, blocks every merge. A reader-writer lock lets readers overlap, but readers and writers still wait for each other.

**Option 2: a lock per node.** Merges change the tree in place, and locks are taken hand over hand:

1. Lock the root first. If the shared tree can be empty, a separate lock guards the root reference and acts as the root's parent.
2. Lock a child only while holding its parent.
3. Release a node only after updating its child list and locking every child the operation will descend into.

Suppose thread 1 locks the root before thread 2. Thread 1 keeps each parent until it holds the children it needs, so it also gets to every deeper node they both need before thread 2 does. A thread therefore only ever waits for threads that locked the root earlier. That rules out a cycle of waiting threads, so there is no deadlock, and the result is the same as running the operations one at a time in root-lock order. Readers must follow the same three steps. A reader that locks one node at a time, without holding the parent, can miss half of a merge.

**Option 3: copy-on-write snapshots.** This is the idea behind multi-version concurrency control (MVCC). A published node is never modified. A merge builds new nodes only on the paths from the root to the places that gain children, points them at the old nodes for everything else, and then swaps in the new root. A reader loads the root once and works on that version for as long as it needs.

```mermaid
graph TD
    R0["old root: a"] --> B0["old b"]
    R0 --> C["c, shared"]
    R1["new root: a"] --> B1["new b"]
    R1 --> C
    B1 --> D["d, added"]
```

Snapshots alone do not stop two writers from losing an update:

```text
writer 1 loads version 0
writer 2 loads version 0
writer 1 builds version 0 + b and publishes it
writer 2 builds version 0 + c and publishes it   <- b is gone
```

When writers build without holding a lock, the publish step has to be a compare-and-swap: replace the root only if it is still the one this writer started from. Here writer 2 finds that the root has moved, discards its attempt, and merges its tree into the new root.

| | One lock | Lock per node | Snapshots |
| --- | --- | --- | --- |
| Two writers | Run one after the other | Can overlap while they are at different nodes | Build at the same time; the one that publishes second retries |
| Lost updates | None | None | None, because of the compare-and-swap |
| Readers | Wait for merges and block them | Consistent only if they take locks the same way | Never wait; see one complete version, which may already be outdated |
| Main cost | No overlap at all | A lock in every node, and every operation passes through the root lock | Copied nodes, repeated work after a conflict |

**Recommendation: snapshots.** Reads of a whole tree are long and merges are usually small compared with the tree, so readers that never block are worth some copying. One lock is the right choice when traffic is low. When writers conflict often, hold a writer lock for the whole merge instead of only the publish step: writers then queue instead of redoing work, and readers still never wait.

This code uses `merge_trees` from Part 1 to make private copies.

```python
import threading


def merge_snapshot(current, incoming):
    """Return a version of current that includes incoming.

    Neither tree is modified. The result reuses nodes from both, and it is
    current itself when incoming adds nothing.
    """
    if current.key != incoming.key:
        raise ValueError("cannot merge trees whose root keys differ")
    added = {child.key: child for child in incoming.children}
    children = []
    changed = False
    for child in current.children:
        match = added.pop(child.key, None)
        merged = child if match is None else merge_snapshot(child, match)
        changed = changed or merged is not child
        children.append(merged)
    if not changed and not added:
        return current
    children.extend(added.values())  # what is left exists only in incoming
    return Node(current.key, children)


class SharedTree:
    """Nodes reachable from a published root are read-only."""

    def __init__(self, root=None):
        self._root = merge_trees(root, None)  # private copy
        self._publish_lock = threading.Lock()

    def snapshot(self):
        return self._root

    def merge(self, incoming):
        incoming = merge_trees(incoming, None)  # the caller keeps its own tree
        while True:
            seen = self._root
            if incoming is None:
                return seen
            merged = incoming if seen is None else merge_snapshot(seen, incoming)
            if merged is seen or self._publish(seen, merged):
                return merged

    def _publish(self, expected, new):
        """Compare-and-swap: install new only if the root is still expected."""
        with self._publish_lock:
            if self._root is not expected:
                return False
            self._root = new
            return True
```

**Why it is right.** The lock makes the check and the assignment one step, so each published version is built from the version just before it. Every merge therefore lands on top of all earlier ones, and none is lost. A failed publish means that another writer succeeded, so the system as a whole always moves forward. A single writer can still lose the race many times in a row, which is another reason to use the writer lock when conflicts are frequent. `snapshot` needs no lock because it loads a single reference, which is atomic in CPython. In Java, an `AtomicReference` for the root does both jobs: `compareAndSet` replaces the lock, and readers are guaranteed to see fully built nodes.

**Pitfalls.**

- Call `snapshot()` once per operation and keep the result. Two calls can return two different versions.
- The copy at the start of `merge` does two jobs. It lets the shared tree reuse nodes of `incoming`; without it, a caller that later edits its own tree would edit published versions as well. It also folds repeated siblings, so the dictionary in `merge_snapshot`, which holds one node per key, cannot drop one. If repeated siblings must stay separate, match both child lists in `merge_snapshot` by `(child.key, i)` too.
- Callers must not modify a snapshot. To enforce that, make `Node` a frozen dataclass whose children are a tuple. Each node must then be built after its children, so use the recursive `merge_group` and wrap every child list in `tuple(...)`.
- An old version stays in memory for as long as some reader holds it.

**Complexity.** Let $m$ be the size of the incoming tree and $W$ the total number of children of the shared nodes it merges with. Copying `incoming` takes $O(m)$, and each attempt takes $O(W + m)$ time and space; untouched subtrees are never visited. A node with a very large number of children is the expensive case, because adding one child copies the whole child list. `merge_snapshot` recurses once per level on which the two trees overlap, so a very deep overlap needs an explicit stack here too. Publishing holds the lock for $O(1)$ time.

## Testing

The checks below cover the cases most likely to break: children in a different order, equal keys under different parents, unequal roots, keys full of punctuation, and a writer that loses the race. `RacingTree` makes that race happen every time by letting a rival writer publish just before the first attempt.

```python
def test_merge():
    first = Node("a", [Node("b", [Node("d")]), Node("c")])
    second = Node("a", [Node("c", [Node("d")]), Node("b", [Node("e")]), Node("f")])
    merged = merge_trees(first, second)
    assert serialize(merged) == "3,1:a2,1:b0,1:d0,1:e1,1:c0,1:d0,1:f"
    assert serialize(first) == "2,1:a1,1:b0,1:d0,1:c"  # the input is unchanged
    try:
        merge_trees(Node("a"), Node("b"))
    except ValueError:
        pass
    else:
        raise AssertionError("different root keys must be rejected")


def test_round_trip():
    odd_keys = Node("3,1:a", [Node(""), Node("0,0:", [Node("\n")]), Node("12")])
    for tree in (None, Node("a"), odd_keys):
        assert deserialize(serialize(tree)) == tree


class RacingTree(SharedTree):
    rival = Node("a", [Node("b")])

    def _publish(self, expected, new):
        if self.rival is not None:
            rival, self.rival = self.rival, None
            self.merge(rival)
        return super()._publish(expected, new)


def test_no_lost_update():
    shared = RacingTree(Node("a"))
    shared.merge(Node("a", [Node("c")]))
    assert serialize(shared.snapshot()) == "2,1:a0,1:b0,1:c"


test_merge()
test_round_trip()
test_no_lost_update()
```

<!-- darkinterview-footer -->
---

*This question is free on DarkInterview. [Practice it in the browser](https://darkinterview.com/collections/linkedin/questions/646d4270-d7ad-49a3-a9dc-678418209bae), and browse the full, regularly updated [LinkedIn question bank](https://darkinterview.com/collections/linkedin).*
