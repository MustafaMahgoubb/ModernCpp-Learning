---
tags: [cpp, cpp/concurrency, cpp/thread-pool, cpp/condition_variable, cpp/atomic]
aliases: [Thread pool, Worker threads, std::condition_variable, Spurious wakeup, std::atomic, Producer consumer]
course: "15 - C++ Concurrency"
videos: "Bonus — Essential Threading Concepts Beyond the Course Videos"
---

# Thread Pools, Condition Variables & Atomics

> [!TIP]
> **TL;DR**: Spawning a new `std::thread` for every small request wastes microseconds on OS thread creation, burns ~1–8 MB of stack RAM per thread, and thrashes CPU caches (**oversubscription**). Production C++ systems solve this with a **Thread Pool**: a fixed bank of reusable **worker threads** (usually `hardware_concurrency()`) sleeping on a **`std::condition_variable`** until tasks arrive in a shared **task queue** protected by a `std::mutex`. For simple counters and flags, **`std::atomic<T>`** replaces locks altogether with single hardware instructions.

| Tool | Header | What it solves | Typical cost |
|---|---|---|---|
| **Thread Pool** | Built from `<thread>`, `<mutex>`, `<condition_variable>`, `<queue>` | Reuses `N` fixed worker threads across thousands of short tasks | Zero thread-spawn overhead per task |
| **`std::condition_variable`** | `<condition_variable>` | Lets threads **sleep (0% CPU)** until a condition becomes true | Kernel sleep/wake only when empty |
| **`std::atomic<T>`** | `<atomic>` | Lock-free thread-safe counters, flags, and pointers | Single atomic CPU instruction (`lock xadd`) |

**Contents**
1. The problem: why "one `std::thread` per task" fails in real systems
2. `std::condition_variable` — sleeping efficiently & spurious wakeups
3. Thread Pool & Worker Threads: architecture + runnable C++17 implementation
4. `std::atomic<T>` — lock-free counters and stop flags

---

## Part 1: The problem — why you don't spawn 10,000 threads

Imagine a web server, image pipeline, or embedded telemetry processor handling 10,000 incoming jobs/second. If you do `std::thread(HandleJob, job)` for every job:
1. **Creation overhead:** Spawning and tearing down an OS thread costs tens of microseconds (often longer than the job itself!).
2. **Memory explosion:** Every OS thread reserves a stack (typically **1 MB on Windows**, **8 MB virtual on Linux**). 2,000 threads = gigabytes of stack space!
3. **Oversubscription & cache thrashing:** If 500 threads fight over 8 CPU cores, the OS wastes massive CPU time context-switching and evicting L1/L2 caches.

**Solution:** Create a fixed number of **worker threads** once at startup (e.g., `std::thread::hardware_concurrency()`), and feed all 10,000 tasks through a shared **task queue**!

---

## Part 2: `std::condition_variable` — event-driven sleeping

How does an idle worker wait for a task to arrive in the queue *without* spinning at 100% CPU (`while (queue.empty()) {}`)?

With a **`std::condition_variable`** (`<condition_variable>`):
1. Worker locks the `std::mutex` with a **`std::unique_lock`** (not `lock_guard`, because `wait()` must temporarily unlock the mutex!).
2. Worker calls **`cv.wait(lock, predicate)`**:
   - If `predicate()` is already `true` → continues immediately.
   - If `predicate()` is `false` → **atomically unlocks `lock` and puts the thread to sleep (0% CPU)**.
3. Producer locks the mutex, pushes a task, unlocks, and calls **`cv.notify_one()`** (or `notify_all()`).
4. Worker wakes up, **re-acquires `lock`**, re-checks `predicate()`, and pops the task!

### Why you MUST pass a predicate to `cv.wait(lock, pred)`
1. **Spurious wakeups:** The OS kernel is allowed to wake a sleeping thread *even when nobody called `notify_one()`*! Without a predicate loop, the worker would pop from an empty queue (crash!).
2. **Lost wakeups:** If the producer called `notify_one()` *before* the worker called `wait()`, checking the predicate (`!tasks.empty()`) first catches the already-queued task immediately instead of sleeping forever.

---

## Part 3: Thread Pool & Worker Threads

### Architecture diagram

```text
  CALLERS (main / network / sensors)
     │  pool.Enqueue(task1)
     │  pool.Enqueue(task2)
     ▼
  ┌───────────────────────────────────────────────┐
  │  TASK QUEUE  (std::queue<std::function<void()>>)│
  │  [ task3 | task4 | task5 | ... ]              │◄── protected by m_Mutex
  └──────────────────────┬────────────────────────┘
                         │  m_CV.notify_one() wakes one sleeping worker
         ┌───────────────┼───────────────┬───────────────┐
         ▼               ▼               ▼               ▼
   ┌───────────┐   ┌───────────┐   ┌───────────┐   ┌───────────┐
   │ Worker #0 │   │ Worker #1 │   │ Worker #2 │   │ Worker #3 │
   │  loop:    │   │  loop:    │   │  loop:    │   │  loop:    │
   │  wait(CV) │   │  wait(CV) │   │  wait(CV) │   │  wait(CV) │
   │  pop task │   │  pop task │   │  pop task │   │  pop task │
   │  unlock!  │   │  unlock!  │   │  unlock!  │   │  unlock!  │
   │  run task │   │  run task │   │  run task │   │  run task │
   └───────────┘   └───────────┘   └───────────┘   └───────────┘
   (Fixed N = hardware_concurrency() threads; created ONCE, joined in ~ThreadPool())
```

Notice the critical detail inside every worker loop: **unlock `m_Mutex` BEFORE running `task()`!** If you kept the mutex locked while running `task()`, only 1 worker could ever run at a time.

### Complete minimal C++17 `ThreadPool` (verified on GCC 11.4.0)

```cpp
#include <atomic>
#include <condition_variable>
#include <functional>
#include <iostream>
#include <mutex>
#include <queue>
#include <thread>
#include <vector>

class ThreadPool {
    std::vector<std::thread> m_Workers;
    std::queue<std::function<void()>> m_Tasks;
    std::mutex m_Mutex;
    std::condition_variable m_CV;
    bool m_Stop{false};

public:
    explicit ThreadPool(size_t count = std::max(1u, std::thread::hardware_concurrency())) {
        for (size_t i = 0; i < count; ++i) {
            m_Workers.emplace_back([this] {
                while (true) {
                    std::function<void()> task;
                    {
                        std::unique_lock<std::mutex> lock(m_Mutex);
                        m_CV.wait(lock, [this] { return m_Stop || !m_Tasks.empty(); });
                        if (m_Stop && m_Tasks.empty()) return;   // graceful drain & exit
                        task = std::move(m_Tasks.front());
                        m_Tasks.pop();
                    }                                            // UNLOCK before running task!
                    task();
                }
            });
        }
    }

    void Enqueue(std::function<void()> task) {
        {
            std::lock_guard<std::mutex> lock(m_Mutex);
            m_Tasks.push(std::move(task));
        }
        m_CV.notify_one();                                       // wake 1 sleeping worker
    }

    ~ThreadPool() {
        {
            std::lock_guard<std::mutex> lock(m_Mutex);
            m_Stop = true;
        }
        m_CV.notify_all();                                       // wake ALL workers to exit
        for (auto& w : m_Workers) w.join();                      // wait for graceful finish
    }
};
```

*(Want `Enqueue()` to return a `std::future<R>`? Wrap the callable in a `std::packaged_task<R()>` and return `pt.get_future()` before pushing it into `m_Tasks`!)*

---

## Part 4: `std::atomic<T>` — lock-free counters & stop flags

For a single primitive variable like a task counter (`int completed = 0;`) or a shutdown flag (`bool stopRequested = false;`), locking a 40-byte `std::mutex` is overkill.

**`std::atomic<T>`** (`<atomic>`) executes reads, writes, and read-modify-write operations (`++`, `fetch_add`, `exchange`, `compare_exchange_weak`) as **indivisible CPU instructions** — zero data races and zero mutex overhead:

```cpp
#include <atomic>
#include <iostream>

int main() {
    std::atomic<int> completed{0};
    {
        ThreadPool pool(4);
        for (int i = 0; i < 8; ++i) {
            pool.Enqueue([&completed] {
                completed.fetch_add(1, std::memory_order_relaxed);   // lock-free!
            });
        }
    }   // ~ThreadPool() drains queue and joins all 4 workers
    std::cout << "ThreadPool completed tasks: " << completed.load() << '\n';  // prints 8
}
```

- **When `std::atomic` is enough:** Single counter, single boolean stop flag, single pointer swap.
- **When you STILL need a `std::mutex`:** Updating **multiple** related variables together (e.g., pushing to a `std::queue` + updating a flag, or transferring money between two bank accounts) — two separate atomics do **not** make a compound operation atomic!

<details><summary>Real-world scenario: embedded / automotive worker pools & bounded queues</summary>

In embedded/automotive gateways (CAN-to-Ethernet, camera frame pipelines), an unbounded `std::queue` inside a thread pool can exhaust RAM if producers outpace workers. Production embedded pools use a **fixed-size ring buffer** (pre-allocated at boot) paired with a counting semaphore or two `condition_variable`s (`notEmpty` + `notFull`) to apply **backpressure** and guarantee deterministic memory usage with zero runtime heap allocations.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Calling `cv.wait(lock)` WITHOUT a predicate | Vulnerable to **spurious wakeups** and **lost wakeups**! Always use `cv.wait(lock, [&]{ return condition; });`. |
| Keeping `m_Mutex` locked while executing `task()` in a worker | Serializes the entire thread pool to 1 active thread! Always pop under the lock, release the lock, then run `task()`. |
| Modifying `m_Stop` without locking `m_Mutex` before `cv.notify_all()` | Race window between worker checking `m_Stop` and going to sleep → missed wakeup / hang on shutdown! Always mutate the predicate under the same mutex. |
| Using `std::atomic<int>` for two separate variables expecting them to stay in sync | Two atomics are NOT jointly atomic! Use a `std::mutex` for multi-variable invariants. |
| Submitting a task that blocks waiting on another task in the same small pool | **Thread-pool starvation deadlock** if all workers are blocked waiting on queued subtasks! Avoid nested blocking waits inside a fixed pool. |

---

## Summary

- A **Thread Pool** pre-spawns `N` fixed **worker threads** that pull jobs from a mutex-protected queue, eliminating thread creation overhead and CPU oversubscription.
- **`std::condition_variable::wait(unique_lock, predicate)`** puts idle workers to sleep at 0% CPU and guards against spurious/lost wakeups.
- **`std::atomic<T>`** gives lock-free, race-free operations on single counters and flags — use `std::mutex` whenever invariants span multiple variables.

---

## Check yourself

<details><summary>1. Why must a thread pool worker unlock `m_Mutex` BEFORE invoking `task()`?</summary>

If `m_Mutex` stays locked while `task()` runs, no other worker can pop a task and no caller can `Enqueue()` a new task — destroying all parallelism.

</details>

<details><summary>2. Why does `cv.wait(lock, predicate)` require `std::unique_lock` instead of `std::lock_guard`?</summary>

Because `wait()` must **unlock** the mutex before putting the thread to sleep (so producers can lock it and push tasks) and **re-lock** it before returning. `std::lock_guard` does not support manual `unlock()`/`lock()`.

</details>

<details><summary>3. Why is `std::atomic<int>` NOT enough to make `std::vector::push_back` thread-safe?</summary>

`std::vector::push_back` updates multiple internal fields (buffer pointer, size, capacity, heap memory) as a multi-step sequence. `std::atomic` only makes a single variable's read/write/RMW indivisible — protecting a container requires a `std::mutex`.

</details>

---

## Interview questions

<details><summary>1. Explain how a Thread Pool works from end to end (enqueue → execution → shutdown).</summary>

At construction, the pool spawns a fixed number of worker threads (typically `hardware_concurrency()`). Each worker loops: acquire `unique_lock`, sleep on `condition_variable::wait(lock, []{ return stop || !tasks.empty(); })`, exit if `stop && tasks.empty()`, otherwise pop one task, **unlock**, and execute it. `Enqueue()` locks the mutex, pushes the task, unlocks, and calls `notify_one()`. The destructor sets `stop = true` under the lock, calls `notify_all()`, and `join()`s every worker so all queued tasks finish cleanly.

</details>

<details><summary>2. What is a spurious wakeup in `std::condition_variable`, and how do you handle it?</summary>

A spurious wakeup occurs when a thread sleeping in `cv.wait()` wakes up even though no thread called `notify_one()` or `notify_all()` (allowed by POSIX/OS kernels for efficiency). You always handle it by checking the condition in a loop — idiomatically by passing a predicate lambda: `cv.wait(lock, [&]{ return ready; });`.

</details>

<details><summary>3. Why must you modify the shared predicate variable under the mutex before calling `cv.notify_one()`, even if the variable is `std::atomic<bool>`?</summary>

Without the mutex, there is a race window: the worker can read `stop == false`, get preempted right before entering kernel sleep, the producer sets `stop = true` and calls `notify_all()` (waking nobody), and then the worker enters sleep **forever** (a lost wakeup). Updating `stop` under the same mutex closes that window completely.

</details>

<details><summary>4. When should you use `std::atomic` vs. `std::mutex`?</summary>

Use `std::atomic<T>` for single-word lock-free primitives (reference counts, statistics counters, shutdown flags, lock-free state machines) where contention is high and the operation is a single read/write/RMW. Use `std::mutex` whenever you must protect a container (`vector`, `map`, `queue`), a struct, or any invariant spanning multiple variables or I/O.

</details>

---

## Related

- [Concurrency Basics & Thread Lifecycle (`join` vs. `detach`)](01-Concurrency-Basics-and-Thread-Lifecycle.md)
- [Synchronization: `mutex`, `lock_guard` & Semaphores](03-Synchronization-Mutex-LockGuard-and-Semaphores.md)
- [Thread Utilities & `std::this_thread`](04-Thread-Utilities-and-this-thread-Namespace.md)
- [Task-Based Concurrency: `std::async` & `std::future`](05-Task-Based-Concurrency-async-and-future.md)
- [Promise/Future Channels & Exception Propagation](06-Promise-Future-Channels-and-Exception-Propagation.md)
