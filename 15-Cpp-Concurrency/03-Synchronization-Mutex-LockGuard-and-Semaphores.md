---
tags: [cpp, cpp/concurrency, cpp/mutex, cpp/semaphore]
aliases: [std::mutex, std::lock_guard, Race condition, Data race, Deadlock, Mutex vs semaphore, std::counting_semaphore, std::binary_semaphore, Critical section]
course: "15 - C++ Concurrency"
videos: "4. Thread Synchronization (std::mutex); 5. std::lock_guard"
---

# Synchronization: `mutex`, `lock_guard` & Semaphores

> [!TIP]
> **TL;DR**: When two threads mutate shared data (`g_Data.push_back(i)`) concurrently without synchronization, they cause a **data race** (Undefined Behavior — corrupted links or wrong `size()`). A **`std::mutex`** enforces **mutual exclusion** so only one thread enters the **critical section** at a time; always manage it with RAII (**`std::lock_guard`** / **`std::scoped_lock`**) so exceptions or early returns never leave a mutex locked (**deadlock**). Unlike a mutex (which has **strict thread ownership** for protecting data), a **semaphore** (C++20 `<semaphore>`) is a **signaling/counting primitive** with **no ownership** — one thread can acquire and a *different* thread can release.

**Contents**
1. OS concurrency glossary (must-know terminologies)
2. The problem: data race on shared `g_Data`
3. Mutual exclusion with `std::mutex` & RAII `std::lock_guard`
4. Deep dive: Mutex vs. Semaphore (binary & counting, C++20) — and when to use each

---

## Part 1: OS concurrency glossary

| Term | Plain-English meaning |
|---|---|
| **Critical Section** | A block of code that accesses shared mutable state (e.g., `g_Data.push_back(i)`) and must not be executed by more than one thread simultaneously. |
| **Mutual Exclusion** | Guarantee that at most **one** thread executes inside a critical section at any instant. |
| **Data Race** | Two+ threads access the **same memory location** concurrently, at least one is a **write**, and there is no synchronization. In C++, a data race is **Undefined Behavior** (crashes, corrupted lists, wrong counts). |
| **Race Condition** | Broader bug: program correctness depends on the unpredictable timing/interleaving of threads (can happen even *with* mutexes if lock granularity is wrong!). |
| **Deadlock** | One or more threads wait forever for a resource/lock that will never be released (e.g., forgetting `unlock()`, or Thread A holds M1 waiting for M2 while Thread B holds M2 waiting for M1). |
| **Livelock** | Threads are NOT blocked, but keep reacting to each other and retrying forever without making progress (like two people sidestepping in a hallway). |
| **Starvation** | A thread is perpetually denied CPU time or a lock because higher-priority or greedier threads keep winning it. |
| **Preemption & Context Switch** | The OS scheduler pauses a running thread at *any* CPU instruction, saves its registers/PC, and switches the core to another thread. |
| **Atomic Operation** | An indivisible operation that completes in a single step — no other thread can observe it half-finished (`std::atomic<int>`). |

---

## Part 2: The problem — data race on `std::list<int> g_Data`

In Video 4, two threads (`Download` and `Download2`) each push `10,000` elements into a shared global `std::list<int> g_Data`. Expected `g_Data.size()` = `20,000`; actual result = `19,917` (or a crash!).

### Why it breaks: non-atomic `push_back` interleaving

`g_Data.push_back(i)` is **not** one CPU instruction — it allocates a node, rewires `tail->next`, updates `tail`, and increments `size` (`read size → add 1 → write size`):

```text
  TIME    THREAD 1 (push_back)              THREAD 2 (push_back)         g_Data.size
  ────    ────────────────────              ────────────────────         ───────────
  t1      read size (= 100)                                              100
  t2      ◄── OS PREEMPTS Thread 1! ──►     read size (= 100)            100
  t3                                        write size = 101             101
  t4      write size = 101 (OVERWRITES!)                                 101  ◄── LOST UPDATE!
          (and linked-list pointers can be half-rewired → segfault!)
```

---

## Part 3: `std::mutex` and RAII `std::lock_guard`

### Manual `lock()` / `unlock()` — and the deadlock trap

```cpp
std::list<int> g_Data;
std::mutex g_Mutex;      // sizeof(std::mutex) == 40 bytes on GCC 11.4.0 64-bit

void Download() {
    for (int i = 0; i < 10000; ++i) {
        g_Mutex.lock();
        g_Data.push_back(i);
        if (i == 500) return;    // BUG! Returns WITHOUT unlock() → Thread 2 DEADLOCKS forever!
        g_Mutex.unlock();
    }
}
```

### The fix: `std::lock_guard` (RAII)

`std::lock_guard<std::mutex>` locks the mutex in its **constructor** and **always** unlocks it in its **destructor** — whether the scope exits normally, via `return`, or via an exception!

```cpp
#include <list>
#include <mutex>

std::list<int> g_Data;
std::mutex g_Mutex;

void Download() {
    for (int i = 0; i < 10000; ++i) {
        std::lock_guard<std::mutex> mtx(g_Mutex);  // locks here
        g_Data.push_back(i);
        if (i == 500) return;                      // ~lock_guard() STILL unlocks g_Mutex!
    }                                              // unlocks at end of each iteration
}
```

**Keep critical sections short!** Putting `lock_guard` *inside* the loop (around only `g_Data.push_back(i)`) lets both threads interleave; locking *outside* the entire loop would serialize the two threads completely.

> [!TIP]
> **Other C++ lock wrappers to know:**
> - **`std::unique_lock<std::mutex>`** (C++11): Like `lock_guard`, plus supports manual `.unlock()`, deferred locking, and is required by `std::condition_variable::wait()`.
> - **`std::scoped_lock`** (C++17): Locks **multiple** mutexes simultaneously using a deadlock-avoidance algorithm (`std::scoped_lock lk(m1, m2);`).

---

## Part 4: Deep dive — Mutex vs. Semaphore (C++20)

This is one of the most frequently asked OS & C++ interview questions.

### What each primitive actually is

```text
  MUTEX (Mutual Exclusion Lock)                 SEMAPHORE (Integer Counter + Wait Queue)
  ┌─────────────────────────────┐               ┌────────────────────────────────────┐
  │ state: LOCKED / UNLOCKED    │               │ counter: N (0, 1, 2, ..., max)     │
  │ owner: Thread ID (STRICT!)  │               │ owner: NONE! (any thread can post) │
  └─────────────────────────────┘               └────────────────────────────────────┘
  • ONLY the thread that called                 • acquire() / wait() / P():
    lock() may call unlock()!                     if counter > 0: --counter (enter)
  • Protects a critical section                   else: sleep until someone releases
    (shared data).                              • release() / signal() / V():
                                                  ++counter & wake a waiting thread
                                                  (CAN be called by a DIFFERENT thread!)
```

### Side-by-side comparison

| Dimension | Mutex (`std::mutex`) | Binary Semaphore (`std::binary_semaphore`, C++20) | Counting Semaphore (`std::counting_semaphore<N>`, C++20) |
|---|---|---|---|
| **Core purpose** | **Mutual exclusion** (protect shared data) | **Thread-to-thread signaling** ("event ready!") | **Resource pool / rate limiting** (allow up to `N` threads) |
| **Ownership** | **Yes** — only the locking thread may unlock it | **No** — Thread A waits, Thread B (or an ISR!) signals | **No** — any thread can `release()` |
| **Counter range** | Binary (locked / unlocked) | `0` or `1` | `0` to `N` |
| **Priority inheritance** | Often supported by OS/RTOS (prevents priority inversion) | No (no owner thread to boost!) | No |
| **Header / C++ standard** | `<mutex>` (C++11) | `<semaphore>` (C++20) | `<semaphore>` (C++20) |

### Verified C++20 examples (GCC 11.4.0, `-std=c++20 -pthread`)

```cpp
#include <iostream>
#include <semaphore>
#include <thread>
#include <vector>

int main() {
    // 1. Binary semaphore: Producer signals Consumer (DIFFERENT threads!)
    std::binary_semaphore dataReady{0};   // starts at 0 (not ready)
    int payload = 0;

    std::jthread consumer([&] {
        dataReady.acquire();              // sleeps until producer calls release()
        std::cout << "Consumer received: " << payload << '\n';
    });

    payload = 42;                         // prepare data
    dataReady.release();                  // wake consumer (impossible with a mutex!)

    // 2. Counting semaphore: allow at most 2 workers into a 2-slot hardware/DB pool
    std::counting_semaphore<2> dbSlots{2};
    std::vector<std::jthread> workers;
    for (int i = 0; i < 4; ++i) {
        workers.emplace_back([&, i] {
            dbSlots.acquire();            // decrements 2→1→0; 3rd & 4th wait
            // ... use 1 of the 2 connection slots ...
            dbSlots.release();            // increments slot & wakes next worker
        });
    }
}
```

### When to use which?
- **Use a Mutex (`std::mutex` + `std::lock_guard`)** whenever you are **protecting shared data** (a `std::list`, `std::map`, buffer, or struct) so only one thread touches it at a time.
- **Use a Binary Semaphore (`std::binary_semaphore`)** for **one-thread-signals-another** synchronization (e.g., an interrupt handler / producer waking a worker thread once a DMA buffer is ready).
- **Use a Counting Semaphore (`std::counting_semaphore<N>`)** to **bound concurrency** to `N` identical resources (e.g., `N` database connections, `N` DMA channels, or producer-consumer bounded ring buffer slots).

<details><summary>Real-world scenario: embedded / RTOS priority inversion — why you never replace a mutex with a binary semaphore</summary>

In embedded RTOSes (FreeRTOS, Zephyr, QNX):
- Suppose Low-priority thread **L** holds a lock, High-priority thread **H** blocks waiting for it, and Medium-priority thread **M** preempts **L**. **H** is stuck waiting behind **M** — that's **priority inversion** (the famous Mars Pathfinder bug!).
- Because a **mutex** tracks its **owner (L)**, the OS can temporarily boost **L**'s priority to **H**'s level (**priority inheritance**) so **L** finishes and releases the lock immediately.
- A **binary semaphore** has **no owner**, so the OS cannot do priority inheritance. Rule in embedded systems: **Mutex for protecting shared resources; Binary Semaphore for ISR-to-task signaling!**

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Calling `mtx.lock()` / `mtx.unlock()` manually | One early `return` or exception causes a permanent deadlock! Always use `std::lock_guard`, `std::unique_lock`, or `std::scoped_lock`. |
| Locking two mutexes in opposite orders (`T1: A→B`, `T2: B→A`) | Classic 2-thread **deadlock**! Always lock in a consistent order or use C++17 `std::scoped_lock lk(mtxA, mtxB);`. |
| Using a binary semaphore to protect a shared data structure | Loses ownership checking and priority inheritance. Use `std::mutex` for mutual exclusion. |
| Calling `mtx.lock()` twice on the same `std::mutex` in the same thread | Undefined Behavior / self-deadlock! Refactor so locking isn't nested (or use `std::recursive_mutex` only if unavoidable). |
| Holding a mutex across a slow I/O call or `sleep_for` | Kills concurrency for every other thread waiting on that mutex. Copy the data out, unlock, then do I/O. |

---

## Summary

- A **data race** (unsynchronized concurrent read+write or write+write) is **Undefined Behavior** in C++.
- **`std::mutex`** enforces mutual exclusion; always pair it with **`std::lock_guard`** (or `scoped_lock`/`unique_lock`) for exception-safe RAII unlocking.
- **Mutex = ownership + protecting shared data**; **Semaphore = counter + signaling / bounding `N` concurrent resources** (no ownership, released by any thread).

---

## Check yourself

<details><summary>1. Why did `g_Data.size()` come out to `19,917` instead of `20,000` in Video 4?</summary>

Two threads called `g_Data.push_back(i)` concurrently without a mutex, causing a **data race**: their non-atomic pointer updates and `size` increments interleaved and overwrote each other.

</details>

<details><summary>2. How does `std::lock_guard` prevent the deadlock from an early `return` or thrown exception?</summary>

`lock_guard` uses **RAII**: its constructor locks the mutex, and C++ guarantees its destructor runs whenever the enclosing block exits (normal end, `return`, or exception stack unwinding), automatically unlocking the mutex.

</details>

<details><summary>3. Can Thread A lock a `std::mutex` and Thread B unlock it? What about a `std::binary_semaphore`?</summary>

- **`std::mutex`:** **No** — unlocking a mutex owned by another thread is Undefined Behavior.
- **`std::binary_semaphore`:** **Yes** — semaphores have no owner, so Thread A can `acquire()` and Thread B can `release()` to signal it.

</details>

---

## Interview questions

<details><summary>1. What is the difference between a mutex and a binary semaphore?</summary>

A **mutex** is a locking mechanism with **strict thread ownership**: only the thread that locked it may unlock it, it is used for **mutual exclusion** around shared data, and OS/RTOS implementations can apply **priority inheritance** to prevent priority inversion. A **binary semaphore** is a **signaling** mechanism with **no ownership**: one thread (or ISR) calls `release()` to wake another thread waiting on `acquire()`.

</details>

<details><summary>2. What is the difference between a data race and a race condition?</summary>

A **data race** is a specific low-level memory hazard: two threads access the same memory location concurrently without synchronization and at least one is a write (Undefined Behavior in C++). A **race condition** is a higher-level logic bug where correctness depends on thread scheduling order — it can still happen even with zero data races (e.g., checking `if (!q.empty())` under Lock 1, releasing, then calling `q.pop()` under Lock 2 while another thread emptied `q` in between).

</details>

<details><summary>3. How do you prevent a classic AB-BA deadlock when two threads need to lock both `mtxA` and `mtxB`?</summary>

Two standard techniques: (1) establish a strict global lock-acquisition order (every thread always locks `mtxA` before `mtxB`), or (2) use C++17 **`std::scoped_lock lk(mtxA, mtxB);`** (or C++11 `std::lock(mtxA, mtxB)` with `std::adopt_lock`), which uses a deadlock-avoidance algorithm to acquire both safely in any order.

</details>

<details><summary>4. Compare `std::lock_guard`, `std::unique_lock`, and `std::scoped_lock`.</summary>

- **`std::lock_guard` (C++11):** Lightest RAII wrapper for **1 mutex**; locks on construction, unlocks on destruction, cannot be manually unlocked or moved.
- **`std::unique_lock` (C++11):** Flexible RAII wrapper for **1 mutex**; supports manual `lock()`/`unlock()`, `defer_lock`, `try_lock`, moving, and is required by `std::condition_variable::wait()`.
- **`std::scoped_lock` (C++17):** Variadic RAII wrapper that locks **1 or more mutexes** deadlock-free — the modern default replacement for `lock_guard`.

</details>

---

## Related

- [Concurrency Basics & Thread Lifecycle (`join` vs. `detach`)](01-Concurrency-Basics-and-Thread-Lifecycle.md)
- [Thread Utilities & `std::this_thread`](04-Thread-Utilities-and-this-thread-Namespace.md)
- [Thread Pools, Condition Variables & Atomics](07-Thread-Pools-Condition-Variables-and-Atomics.md)
