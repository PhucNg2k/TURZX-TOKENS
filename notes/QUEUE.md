# Python Queue Module Notes

This file explains the key behaviors and implementation details of the Python `queue.py` module.

## Queue Types

- `Queue`
  - A thread-safe, bounded or unbounded FIFO queue.
  - Uses `collections.deque` internally.
  - Supports blocking and non-blocking put/get operations.
  - Supports task tracking with `task_done()` and `join()`.

- `PriorityQueue`
  - Inherits from `Queue`.
  - Uses a binary heap (`heapq`) internally.
  - Returns items in priority order (smallest first).

- `LifoQueue`
  - Inherits from `Queue`.
  - Uses a list internally.
  - Acts like a stack (last-in, first-out).

- `SimpleQueue`
  - A lightweight unbounded FIFO queue.
  - Uses `collections.deque` and `threading.Semaphore`.
  - Does not support `task_done()` or `join()`.

## Thread Safety Mechanisms

- `mutex`: a `threading.Lock` protecting all queue mutations.
- `not_empty`: condition variable used by `get()` to wait until an item is available.
- `not_full`: condition variable used by `put()` to wait until there is free space.
- `all_tasks_done`: condition variable used by `join()` to wait until all tasks are finished.

## `Queue` Behavior

### `put(item, block=True, timeout=None)`
- Adds an item to the queue.
- If `maxsize > 0` and the queue is full:
  - `block=False` raises `Full` immediately.
  - `block=True` waits until space becomes available.
  - `timeout` bounds the wait time and raises `Full` if time expires.
- Increments `unfinished_tasks` for task tracking.
- Notifies `not_empty` after enqueueing.

### `get(block=True, timeout=None)`
- Removes and returns the next item.
- If the queue is empty:
  - `block=False` raises `Empty` immediately.
  - `block=True` waits until an item arrives.
  - `timeout` bounds the wait time and raises `Empty` if time expires.
- Notifies `not_full` after dequeuing.

### `task_done()` and `join()`
- `task_done()` decrements `unfinished_tasks` and signals `all_tasks_done` when it reaches zero.
- `join()` blocks until `unfinished_tasks` is zero.
- This is a consumer-side mechanism for tracking work completion.

## Implementation Hooks

- `_init(maxsize)`: initialize the internal storage.
- `_qsize()`: return current queue size.
- `_put(item)`: store a new item.
- `_get()`: remove and return an item.

These are overridden by subclasses to implement different queue behaviors.

## Exceptions

- `Empty`: raised when a non-blocking `get()` finds no item.
- `Full`: raised when a non-blocking `put()` finds no free slot.

## Notes

- `qsize()`, `empty()`, and `full()` are approximate and not reliable under race conditions.
- `Queue` is safe for multiple producers and consumers, while `SimpleQueue` is simpler and does not support task tracking.
