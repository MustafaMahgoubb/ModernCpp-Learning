---
tags: [cpp, cpp/concurrency, moc]
aliases: [Section 15, C++ Concurrency, Multithreading, std::thread, std::mutex, std::async, Thread Pool]
course: "15 - C++ Concurrency"
---

# 15 · C++ Concurrency

From OS threading fundamentals and `std::thread` lifecycles (`join` vs. `detach`) to `std::ref` argument forwarding, mutexes vs. semaphores, `std::this_thread` scheduling, task-based concurrency (`std::async`, `std::future`, `std::promise`, exception propagation), and production building blocks (Thread Pools, `std::condition_variable`, and `std::atomic`).

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [Concurrency Basics & Thread Lifecycle (`join` vs. `detach`)](01-Concurrency-Basics-and-Thread-Lifecycle.md) | process vs. thread memory map, `std::thread`, deep dive on `join()` vs. `detach()`, C++20 `std::jthread` |
| 02 | [Passing Arguments to Threads & `std::ref`](02-Passing-Arguments-and-std-ref.md) | why `std::thread` decay-copies even for `const T&`, `std::reference_wrapper`, 3-way comparison |
| 03 | [Synchronization: `mutex`, `lock_guard` & Semaphores](03-Synchronization-Mutex-LockGuard-and-Semaphores.md) | OS concurrency glossary, data races, `std::mutex` + RAII `lock_guard`, detailed Mutex vs. Semaphore (C++20) |
| 04 | [Thread Utilities & `std::this_thread`](04-Thread-Utilities-and-this-thread-Namespace.md) | `get_id`, `native_handle`, `hardware_concurrency`, `sleep_for`, drift-free `sleep_until`, `yield` |
| 05 | [Task-Based Concurrency: `std::async` & `std::future`](05-Task-Based-Concurrency-async-and-future.md) | high-level tasks, `launch::async` vs. `launch::deferred`, temporary-future trap, `wait_for`/`wait_until` |
| 06 | [Promise/Future Channels & Exception Propagation](06-Promise-Future-Channels-and-Exception-Propagation.md) | one-shot `promise` → shared state → `future` channel, `set_value`, `set_exception` & `std::current_exception` |
| 07 | [Thread Pools, Condition Variables & Atomics](07-Thread-Pools-Condition-Variables-and-Atomics.md) | worker-thread pool architecture + runnable C++17 `ThreadPool`, `condition_variable` & spurious wakeups, `std::atomic` |

**Suggested order:** 01 → 02 → 03 → 04 → 05 → 06 → 07. Notes 01–04 cover low-level OS threads & synchronization; Notes 05–06 cover high-level tasks & channels; Note 07 ties everything together into a real-world Thread Pool.

## Course videos → notes

<details><summary>Which video is covered where</summary>

| Video | Note(s) |
|---|---|
| 1. Concurrency Basics | 01 |
| 2. Thread Creation (`std::thread`) | 01 |
| 3. Passing Arguments To Threads | 02 |
| 4. Thread Synchronization (`std::mutex`) | 03 |
| 5. `std::lock_guard` | 03 |
| 6. `std::thread` Functions & `std::this_thread` Namespace | 04 |
| 7. Task Based Concurrency - Part I | 05 |
| 8. Task Based Concurrency - Part II | 05 |
| 9. Launch Policies | 05 |
| 10. `std::future` Wait Functions | 05 |
| 11. Using `std::promise` | 06 |
| 12. Propagating Exceptions Across Threads | 06 |
| *(Bonus: Thread Pools, Worker Loops, `condition_variable`, `atomic`)* | 07 |

</details>

## Concurrency toolkit at a glance

```text
  Low-level Threads (<thread>)
    ├── std::thread t(fn, args...)   ──► decay-copies args; wrap refs with std::ref / std::cref
    ├── t.join() / t.detach()        ──► MUST call one before ~thread() (or std::terminate()!)
    └── std::this_thread::           ──► get_id(), sleep_for(), sleep_until() (no drift), yield()

  Synchronization (<mutex>, <semaphore>, <condition_variable>, <atomic>)
    ├── std::mutex + lock_guard      ──► strict thread ownership; protects shared data
    ├── std::binary/counting_sem     ──► C++20; NO ownership; signaling & N-slot resource pools
    ├── std::condition_variable      ──► 0% CPU sleep until predicate holds (guards spurious wakeups)
    └── std::atomic<T>               ──► lock-free single counters & flags

  High-level Tasks & Channels (<future>)
    ├── std::async(launch::async, …) ──► returns std::future<R> (store it! temp blocks at ;)
    ├── std::promise ↔ std::future   ──► one-shot thread-safe value/exception channel
    └── Thread Pool (Note 07)        ──► fixed N workers + task queue + mutex + CV
```

## Quick revision

<details><summary>The whole section on one screen</summary>

- **Threads share heap & globals**, each has its **own stack & registers**; compile with `-pthread` on Linux.
- **`join()`** waits & reaps (safe default, use RAII or C++20 `std::jthread`); **`detach()`** runs as an unjoinable daemon (dies if `main()` exits, never pass local references!). Forgetting both calls `std::terminate()`.
- **`std::thread` always decay-copies arguments**: `const T&` silently makes a 2nd copy and `T&` fails to compile unless you wrap with **`std::ref(x)` / `std::cref(x)`** (`std::reference_wrapper<T>`).
- **Data race = UB**: protect shared mutable state with **`std::mutex` + `std::lock_guard`** (or C++17 `std::scoped_lock` for multiple mutexes).
- **Mutex vs. Semaphore**: Mutex has **strict ownership** (protects data, supports priority inheritance); Semaphore (C++20 `<semaphore>`) has **no ownership** (thread-to-thread signaling & N-slot resource pools).
- **`std::this_thread`**: `sleep_for` (relative), `sleep_until` with `steady_clock` (drift-free periodic loops), `yield()` (scheduler hint — does NOT sleep!).
- **`std::async`**: always pass `std::launch::async` when you require a thread, and **store the `std::future`** (discarded temp blocks at `;`). Poll with `wait_for`/`wait_until` (`ready`, `timeout`, `deferred`).
- **`std::promise` / `std::future`**: one-shot thread-safe channel; propagate exceptions via `set_exception(std::current_exception())` (no slicing) → rethrown on `future.get()`.
- **Thread Pool**: fixed `hardware_concurrency()` workers sleeping on `cv.wait(unique_lock, pred)`, popping tasks, unlocking **before** executing `task()`, and draining gracefully in `~ThreadPool()`.

</details>
