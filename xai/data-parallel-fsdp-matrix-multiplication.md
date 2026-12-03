# Data Parallel & FSDP Matrix Multiplication

## Problem Statement

This question tests your understanding of **distributed systems intuition** and **NumPy fundamentals**. You are given starter code with a `Communicator` class that simulates inter-device communication using Queues. Your task is to implement two parallel matrix multiplication strategies:

1. **Data Parallel (DP)**: Split matrix A row-wise across devices. Each device computes its partial result using the full matrix B, then gathers results to rank 0.
2. **Fully Sharded Data Parallel (FSDP)**: Both A (row-wise) and B (column-wise) are sharded across devices. Each device uses an all-gather pattern — rotating B shards across devices and accumulating partial results.

### Starter Code

```python
import threading
import numpy as np
from queue import Queue

class Communicator:
    """Simulates inter-device communication using Queues."""
    def __init__(self, num_devices: int):
        self.num_devices = num_devices
        self.inboxes = [Queue() for _ in range(num_devices)]

    def send(self, src: int, dst: int, data: np.ndarray) -> None:
        self.inboxes[dst].put((src, data))

    def recv(self, dst: int) -> tuple:
        return self.inboxes[dst].get()

def compute_fn(comm, rank, a_chunk, b, result):
    """
    TODO: Per-device compute function for Data Parallel strategy.
    Each device computes a_chunk @ b, then sends result to rank 0.
    """
    # YOUR CODE HERE
    pass

def dp_mat_mul(a: np.ndarray, b: np.ndarray, num_devices: int) -> np.ndarray:
    """
    Data Parallel Matrix Multiplication.
    Split A row-wise; each device computes partial result; gather to rank 0.
    """
    comm = Communicator(num_devices)
    result = [None]
    a_chunks = np.array_split(a, num_devices, axis=0)

    threads = []
    for rank in range(num_devices):
        t = threading.Thread(
            target=compute_fn,
            args=(comm, rank, a_chunks[rank], b, result)
        )
        threads.append(t)
        t.start()

    for t in threads:
        t.join()

    return result[0]

def fsdp_mat_mul(a: np.ndarray, b: np.ndarray, num_devices: int) -> np.ndarray:
    """
    Fully Sharded Data Parallel Matrix Multiplication.
    TODO: Implement from scratch.
    Both A (row-wise) and B (column-wise) are sharded across devices.
    Use all-gather: rotate B shards, each device accumulates partial results.
    """
    # YOUR CODE HERE
    pass

if __name__ == "__main__":
    np.random.seed(42)
    M, K, N, num_devices = 8, 6, 4, 2
    a = np.random.randn(M, K)
    b = np.random.randn(K, N)
    expected = a @ b

    result_dp = dp_mat_mul(a, b, num_devices)
    assert np.allclose(result_dp, expected), "DP result mismatch!"
    print("DP passed!")

    result_fsdp = fsdp_mat_mul(a, b, num_devices)
    assert np.allclose(result_fsdp, expected), "FSDP result mismatch!"
    print("FSDP passed!")
```

### Constraints

- Use the provided `Communicator` class for all inter-device communication
- Each device (thread) should only access its own shard of data — no shared memory shortcuts
- Results must be numerically equivalent to `a @ b` (verified via `np.allclose`)
- Your solution should work for any `num_devices` that evenly divides both M and N

### Test Cases

```python
# Test 1: Basic 2-device DP
np.random.seed(42)
a = np.random.randn(8, 6)
b = np.random.randn(6, 4)
assert np.allclose(dp_mat_mul(a, b, 2), a @ b)

# Test 2: Basic 2-device FSDP
assert np.allclose(fsdp_mat_mul(a, b, 2), a @ b)

# Test 3: 4-device DP
a = np.random.randn(16, 8)
b = np.random.randn(8, 12)
assert np.allclose(dp_mat_mul(a, b, 4), a @ b)

# Test 4: 4-device FSDP
assert np.allclose(fsdp_mat_mul(a, b, 4), a @ b)

# Test 5: Single device (degenerate case)
a = np.random.randn(4, 3)
b = np.random.randn(3, 5)
assert np.allclose(dp_mat_mul(a, b, 1), a @ b)
assert np.allclose(fsdp_mat_mul(a, b, 1), a @ b)
```

## Solution Approach

### Key Concepts

**Data Parallel (DP):**
- The simplest parallelism strategy — replicate the model (matrix B) on all devices, split the data (matrix A)
- Each device computes a local result independently: `a_chunk @ b`
- Only communication needed: gather partial results to rank 0
- Communication cost: O(M/D × N) per device sending to rank 0, where D = num_devices

**Fully Sharded Data Parallel (FSDP):**
- Both matrices are sharded — A row-wise, B column-wise
- No single device holds the full B, so a naive `a_chunk @ b_shard` only produces a partial column block
- Key insight: use a **ring all-gather** pattern — rotate B shards across devices so each device eventually sees all column shards
- Each device accumulates partial results `a_chunk @ b_shard_j` and places them in the correct column positions
- Communication cost: O(K × N/D) per rotation step, D-1 rotation steps total

### Part 1: Data Parallel Implementation

```python
def compute_fn(comm, rank, a_chunk, b, result):
    """
    Per-device compute function for Data Parallel strategy.
    Each device computes a_chunk @ b, then sends result to rank 0.
    """
    local_result = a_chunk @ b

    if rank == 0:
        # Rank 0 collects all partial results
        parts = [None] * comm.num_devices
        parts[0] = local_result

        for _ in range(1, comm.num_devices):
            src, data = comm.recv(0)
            parts[src] = data

        # Concatenate row-wise in rank order
        result[0] = np.concatenate(parts, axis=0)
    else:
        # Other ranks send their results to rank 0
        comm.send(rank, 0, local_result)
```

**How it works:**
1. Each device computes `a_chunk @ b` — a partial block of rows of the final result
2. Non-zero ranks send their partial results to rank 0 via the communicator
3. Rank 0 collects all partial results, indexing by source rank to maintain row order
4. Rank 0 concatenates the partial results along axis 0 to reconstruct the full result

**Why `parts[src] = data`?** Messages may arrive out of order. By storing each result at index `src`, we guarantee correct row ordering regardless of arrival order.

### Part 2: FSDP Implementation

```python
def fsdp_mat_mul(a: np.ndarray, b: np.ndarray, num_devices: int) -> np.ndarray:
    """
    Fully Sharded Data Parallel Matrix Multiplication.
    Both A (row-wise) and B (column-wise) are sharded across devices.
    """
    comm = Communicator(num_devices)
    results = [None] * num_devices

    a_chunks = np.array_split(a, num_devices, axis=0)  # Row-wise split
    b_chunks = np.array_split(b, num_devices, axis=1)  # Column-wise split

    def fsdp_worker(rank, a_chunk, b_shard):
        N = b.shape[1]
        local_result = np.zeros((a_chunk.shape[0], N))

        # Determine column ranges for each shard
        col_sizes = [np.array_split(b, num_devices, axis=1)[i].shape[1]
                     for i in range(num_devices)]
        col_offsets = [sum(col_sizes[:i]) for i in range(num_devices)]

        # Compute with initial local shard
        current_shard = b_shard
        current_owner = rank

        for step in range(num_devices):
            # Compute partial result and place in correct columns
            partial = a_chunk @ current_shard
            col_start = col_offsets[current_owner]
            col_end = col_start + col_sizes[current_owner]
            local_result[:, col_start:col_end] = partial

            if step < num_devices - 1:
                # Ring rotation: send current shard to next, receive from previous
                next_rank = (rank + 1) % num_devices
                prev_rank = (rank - 1) % num_devices

                comm.send(rank, next_rank, (current_owner, current_shard))
                src, (shard_owner, received_shard) = comm.recv(rank)

                current_shard = received_shard
                current_owner = shard_owner

        results[rank] = local_result

    threads = []
    for rank in range(num_devices):
        t = threading.Thread(
            target=fsdp_worker,
            args=(rank, a_chunks[rank], b_chunks[rank])
        )
        threads.append(t)
        t.start()

    for t in threads:
        t.join()

    # Each device has its rows of the final result — concatenate
    return np.concatenate(results, axis=0)
```

**How it works:**
1. Matrix A is split row-wise and B is split column-wise across devices
2. Each device starts with its own shard of B and computes `a_chunk @ b_shard`
3. **Ring all-gather**: each device passes its B shard to the next device in a ring topology
4. After each rotation, the device computes another partial result with the received shard and places it in the correct column positions
5. After `num_devices` steps, every device has computed all column blocks of its row range
6. Final concatenation assembles the complete result

**Why track `current_owner`?** As B shards rotate through the ring, we need to know which column range each shard corresponds to. The owner index maps to the original column offset.

**Communication pattern:**
```
Step 0: Device i computes with B_shard[i]        (local, no communication)
Step 1: Device i receives B_shard[i-1] from ring  (one send + one recv)
Step 2: Device i receives B_shard[i-2] from ring  (one send + one recv)
...
Step D-1: Final rotation, all shards seen
```

### Complexity Analysis

| Strategy | Computation per device | Communication per device | Memory per device |
|----------|----------------------|-------------------------|-------------------|
| **DP** | O(M/D × K × N) | O(M/D × N) — one gather | O(K × N) for full B |
| **FSDP** | O(M/D × K × N) total | O((D-1) × K × N/D) — ring rotations | O(K × N/D) for B shard |

Key tradeoff: DP uses less communication but requires each device to store the full B matrix. FSDP reduces per-device memory at the cost of more communication rounds.

## Follow-Up Discussion Topics

### Why FSDP Over DP?

In real-world LLM training, model parameters can be hundreds of billions. DP replicates the full model on every device, which is infeasible when a single GPU has 80GB memory but the model requires 400GB. FSDP shards both parameters and optimizer states, reducing per-device memory from O(Model) to O(Model/D).

### Communication Patterns in Practice

| Pattern | Used By | Description |
|---------|---------|-------------|
| All-Reduce | DP gradient sync | Sum gradients across all devices |
| All-Gather | FSDP forward pass | Reconstruct full parameters from shards |
| Reduce-Scatter | FSDP backward pass | Reduce gradients + scatter to shard owners |
| Ring topology | NCCL backend | Bandwidth-optimal for large tensors |
| Tree topology | Small messages | Latency-optimal for small tensors |

### Hybrid Parallelism (Real xAI/Grok Scale)

Training Grok-scale models uses multiple parallelism strategies simultaneously:

- **FSDP** across nodes: shard model parameters across machines
- **Tensor Parallel (TP)** within a node: split individual matrix multiplications across GPUs on the same machine (fast NVLink)
- **Pipeline Parallel (PP)**: split model layers across stages, process micro-batches in pipeline fashion
- **Sequence Parallel (SP)**: shard along the sequence dimension for long-context training

<!-- darkinterview-footer -->
---

*This question is free on DarkInterview. [Practice it in the browser](https://darkinterview.com/collections/xai/questions/b041dd7c-7b7c-4663-87dd-a605f9802546), and browse the full, regularly updated [xAI question bank](https://darkinterview.com/collections/xai).*
