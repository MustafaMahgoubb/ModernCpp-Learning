---
tags: [cpp, cpp/concurrency, cpp/thread]
aliases: [std::thread, Concurrency basics, join vs detach, Process vs thread, Thread lifecycle, std::jthread]
course: "15 - C++ Concurrency"
videos: "1. Concurrency Basics; 2. Thread Creation (std::thread)"
---

# Concurrency Basics & Thread Lifecycle (`join` vs. `detach`)

> [!TIP]
> **TL;DR**: A **process** owns an isolated virtual address space; **threads** inside that process share the same **heap, globals, and code**, while each thread gets its own **private stack and CPU registers**. In C++11, `std::thread` launches a callable on a new OS thread and returns immediately. Before a `std::thread` object is destroyed, you **must** either call **`join()`** (wait until it finishes — the safe default) or **`detach()`** (let it run independently in the background — rarely safe); forgetting both calls `std::terminate()` and crashes the program.

| Dimension | `t.join()` | `t.detach()` |
|---|---|---|
| Caller behavior | **Blocks** until thread `t` finishes | **Returns immediately**; `t` runs independently |
| Ownership | Parent owns & waits for completion | OS runtime owns the background thread |
| After call: `t.joinable()` | `false` | `false` (irreversible — can **never** re-join!) |
| If `main()` exits early | Impossible — `main()` waited | **Process kills detached threads mid-work!** |
| Safe to access caller locals? | Yes (caller's stack stays alive) | **DANGEROUS** (caller's stack may unwind → UB!) |
| OS resource cleanup | Reaped when `join()` returns | Reaped automatically by OS when thread exits |
| When to use | **99% of cases** (default choice) | Truly fire-and-forget daemon tasks that own all their data |

**Contents**
1. The problem: blocking the main thread freezes the application
2. OS fundamentals: process vs. thread in memory
3. Creating threads with `std::thread`
4. Deep dive: `join()` vs. `detach()` — lifecycle, traps, and when to use each

---

## Part 1: The problem — single-threaded apps freeze on long work

Every program starts with one thread: the **main (primary) thread**. In a GUI app (like the course's Qt button example) or an interactive CLI, that single thread handles **both** user input and application logic. If `Download()` takes 5 seconds on the main thread, the UI freezes ("Not Responding"):

```text
  SINGLE THREAD (blocking):
  main: [Start]──[====== Download() 5s (UI FROZEN!) ======]──[Next operation]

  MULTITHREADED (concurrent):
  main:   [Start]──spawn──[Next operation / UI stays responsive!]──join()──[Done]
                      │                                               ▲
  worker:             └───[====== Download() runs in parallel ======]─┘
```

- **Concurrency:** Structuring a program so multiple tasks make progress in overlapping time periods (works even on 1 CPU core via OS time-slicing).
- **Parallelism:** Executing multiple tasks at the **exact same instant** on multiple CPU cores.

---

## Part 2: OS fundamentals — Process vs. Thread in memory

Before using `std::thread`, picture what the OS actually creates:

```text
  ONE OS PROCESS (isolated virtual address space)
  ┌─────────────────────────────────────────────────────────────────────┐
  │  SHARED BY ALL THREADS IN THIS PROCESS                              │
  │   • Code (.text)        — compiled machine instructions             │
  │   • Globals / Statics   — g_Data, std::cout, static variables       │
  │   • Heap (new / malloc) — dynamically allocated objects             │
  │   • OS Resources        — open file descriptors, sockets            │
  ├───────────────────────────────┬─────────────────────────────────────┤
  │  MAIN THREAD (private)        │  WORKER THREAD (private)            │
  │   • Own Stack (local vars)    │   • Own Stack (local vars)          │
  │   • Own Registers & PC        │   • Own Registers & PC              │
  │   • Own Thread ID             │   • Own Thread ID                   │
  └───────────────────────────────┴─────────────────────────────────────┘
```

- **Why threads are fast to create & communicate:** No separate address space; threads share the heap and globals directly.
- **Why threads are dangerous:** Because they share the heap and globals, two threads writing to the same object without synchronization cause a **data race** (covered in [Synchronization, Mutex & Semaphores](03-Synchronization-Mutex-LockGuard-and-Semaphores.md)).

---

## Part 3: Creating threads with `std::thread`

`std::thread` (`<thread>`) accepts **any callable** (function pointer, functor, lambda, member function) and starts it on a new OS thread immediately. On GCC 11.4.0 (64-bit Linux), `sizeof(std::thread) == 8` bytes (wrapping a `pthread_t` handle).

```cpp
#include <iostream>
#include <list>
#include <thread>

std::list<int> g_Data;
constexpr int SIZE = 5'000'000;

void Download() {
    std::cout << "[Downloader] Started download\n";
    for (int i = 0; i < SIZE; ++i) {
        g_Data.push_back(i);
    }
    std::cout << "[Downloader] Finished download\n";
}

int main() {
    std::cout << "[main] User started an operation\n";
    std::thread thDownloader(Download);     // returns immediately!
    std::cout << "[main] User started another operation\n";

    if (thDownloader.joinable()) {
        thDownloader.join();                // wait until Download() finishes
    }
}
```

*(On Linux with GCC/Clang, always link with **`-pthread`**: `g++ -std=c++17 -pthread main.cpp`.)*

---

## Part 4: Deep dive — `join()` vs. `detach()`

### The `std::thread` lifecycle state machine

```text
  std::thread t(fn);    ──►  [ JOINABLE ] (t.joinable() == true, owns live OS thread)
                                │   │   │
           t.join() ────────────┘   │   └──────────── ~thread() called while STILL joinable!
             │                      │                       │
             ▼                      │ t.detach()            ▼
    [ BLOCKS caller until           │               std::terminate()!
      fn() returns, reaps           ▼               (IMMEDIATE CRASH!)
      OS thread ]            [ DETACHED ]
             │               (OS owns thread;
             ▼                t.joinable() == false;
    [ NOT JOINABLE ]          CANNOT re-join ever!)
    (safe to destroy t)
```

### Why destroying a joinable `std::thread` calls `std::terminate()`
When `t` goes out of scope while still running, C++ refuses to guess between two bad defaults:
- **Implicit `join()`** could silently freeze a destructor forever (or deadlock).
- **Implicit `detach()`** could silently let the thread keep reading destroyed stack variables (memory corruption).

So the standard forces **you** to decide explicitly — if you don't, `~thread()` aborts the process via `std::terminate()`.

### Detailed comparison: `join()` vs. `detach()`

1. **What `join()` does:**
   - Suspends the calling thread until the child thread's function returns.
   - Reaps the child thread's OS resources (stack, kernel thread descriptor).
   - Establishes a **happens-before** memory synchronization barrier: everything the worker wrote before exiting is guaranteed visible to the caller after `join()` returns.
   - Sets `t.joinable()` to `false`.

2. **What `detach()` does:**
   - Severs the link between the C++ `std::thread` object `t` and the underlying OS thread.
   - `t` immediately becomes empty (`t.joinable() == false`) and can be destroyed safely.
   - The OS thread keeps running in the background (a **daemon thread**), and the OS automatically frees its stack/descriptor when it finishes.
   - **Critical trap #1 (Process exit):** When `main()` returns, the OS terminates the entire process — any still-running detached threads are **killed abruptly mid-execution** (destructors don't run, files may be half-written). That's why in Video 2 the instructor saw no output from the detached thread until he paused `main()`.
   - **Critical trap #2 (Dangling stack references):** If a detached thread holds a pointer or reference to a local variable from the function that spawned it, and that function returns, the detached thread accesses freed stack memory → **Undefined Behavior**!

```cpp
// BUG: classic detached-thread dangling reference!
void BadSpawn() {
    int localCounter = 0;
    std::thread t([&localCounter] {
        // BadSpawn() may ALREADY have returned! localCounter is GONE!
        localCounter = 42;   // UNDEFINED BEHAVIOR!
    });
    t.detach();              // Never pass local references to detached threads!
}
```

### When to use which?
- **Use `join()` (almost always):**
  - You need the result or side-effects of the thread before continuing or shutting down cleanly.
  - The thread accesses any data owned by the caller's scope.
  - You want deterministic, graceful shutdown (no mid-write crashes on exit).
- **Use `detach()` (rare — only if ALL 3 hold):**
  - It is a true long-lived background daemon (e.g., background file-change monitor or periodic telemetry uploader) whose exact exit time you don't care about.
  - It **owns** all data it touches (passed by value / `std::shared_ptr` — **zero** raw pointers or references to caller locals).
  - You accept that it may be abruptly killed if the process exits.

> [!TIP]
> **C++20 `std::jthread` (joining thread):** In C++11/17, if an exception is thrown between `std::thread t(fn);` and `t.join();`, `~thread()` runs while `t` is still joinable → `std::terminate()`! **C++20 `std::jthread`** fixes this via RAII: its destructor automatically signals a `stop_token` and calls `join()` if still joinable. In C++11/17, wrap `std::thread` in a tiny RAII `ScopedThread` guard or use `std::async` / a thread pool.

<details><summary>Real-world scenario: graceful shutdown in embedded / automotive services</summary>

In automotive ECUs and Linux daemon services, `detach()` is almost **banned** by coding standards (MISRA / AUTOSAR C++14) because detached threads cause race conditions during shutdown (touching destroyed singletons or hardware registers after `main()` starts tearing down). Instead, every worker thread is stored in a manager object, signaled to stop via an `std::atomic<bool>` (or C++20 `std::stop_token`), and explicitly **`join()`ed** during shutdown.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Letting a `std::thread` go out of scope without `join()` or `detach()` | Calls `std::terminate()`! Always `join()` (including on exception paths via RAII / C++20 `std::jthread`). |
| Calling `t.join()` twice or after `t.detach()` | Throws `std::system_error` (`invalid_argument`). Guard with `if (t.joinable()) t.join();`. |
| Passing local references `[&x]` to a `detach()`ed thread | Dangling reference when caller returns → UB! Copy or move data (`[x]`, `std::shared_ptr`) into detached threads. |
| Copying a `std::thread` (`std::thread t2 = t1;`) | `std::thread` is **move-only** (unique ownership of an OS thread). Use `std::move(t1)`. |
| Forgetting `-pthread` on Linux GCC/Clang | Linker error or runtime crash (`Enable multithreading to use std::thread`). Always compile with `-pthread`. |

---

## Summary

- Processes isolate memory; threads share **heap/globals/code** and have private **stacks/registers**.
- `std::thread t(callable)` starts execution immediately and is **move-only**.
- Every joinable `std::thread` **must** be either `join()`ed or `detach()`ed before destruction, or `std::terminate()` aborts the process.
- Prefer **`join()`** (or C++20 **`std::jthread`**) for safe, deterministic lifetimes; use `detach()` only for self-contained fire-and-forget daemons.

---

## Check yourself

<details><summary>1. What happens if `std::thread t(fn);` is created inside a function, an exception is thrown before `t.join()`, and `t` is destroyed during stack unwinding?</summary>

`t.joinable()` is still `true` when `~thread()` runs, so `~thread()` immediately calls **`std::terminate()`**, aborting the entire program — even if there is a `catch` block higher up! (Use RAII / C++20 `std::jthread` to prevent this.)

</details>

<details><summary>2. Can you call `t.join()` after calling `t.detach()`?</summary>

**No.** Detaching is permanent and sets `t.joinable()` to `false`. Calling `t.join()` on a non-joinable thread throws `std::system_error`.

</details>

<details><summary>3. Why did the detached `Download()` thread in Video 2 print nothing before the instructor paused `main()`?</summary>

Because `main()` returned immediately after `detach()`, causing the OS to terminate the entire process before the detached thread had time to finish executing.

</details>

---

## Interview questions

<details><summary>1. What is the difference between a process and a thread at the OS level?</summary>

A **process** has its own isolated virtual address space, file descriptor table, and memory mappings — creating one is expensive and inter-process communication (IPC) requires OS mechanisms (pipes, sockets, shared memory). A **thread** is an execution unit *inside* a process: threads share the process's heap, globals, code, and file descriptors, while each thread has its own stack, program counter, registers, and thread ID. Threads are cheaper to create and context-switch, but require synchronization when accessing shared memory.

</details>

<details><summary>2. Compare `join()` and `detach()` on `std::thread`. Why is `detach()` rarely recommended in production C++?</summary>

`join()` blocks the caller until the thread finishes, reaps its resources, and guarantees memory visibility of its results. `detach()` disassociates the `std::thread` handle so the OS cleans up the thread asynchronously. `detach()` is rarely recommended because: (1) it makes lifetime management error-prone (dangling references to caller locals or globals destroyed during shutdown), (2) there is no built-in way to wait for graceful completion before process exit, and (3) exceptions or errors inside the thread are harder to observe.

</details>

<details><summary>3. Why does `std::thread`'s destructor call `std::terminate()` instead of implicitly calling `join()` or `detach()`?</summary>

Implicit `detach()` is a silent memory-corruption hazard (the thread could keep touching destroyed stack variables). Implicit `join()` can silently hang a destructor or cause deadlocks when unwinding from an exception. The C++11 committee chose fail-fast `std::terminate()` so bugs are caught loudly; C++20 later introduced `std::jthread` with cooperative cancellation (`std::stop_token`) + RAII `join()`.

</details>

<details><summary>4. What is the difference between concurrency and parallelism?</summary>

**Concurrency** is about *structure* — dealing with multiple tasks in overlapping time intervals (even on a single core via OS time-slicing, e.g., keeping a UI responsive while waiting on I/O). **Parallelism** is about *execution* — literally running multiple computations at the exact same instant across multiple CPU cores to increase throughput.

</details>

---

## Related

- [Passing Arguments to Threads & `std::ref`](02-Passing-Arguments-and-std-ref.md)
- [Synchronization: `mutex`, `lock_guard` & Semaphores](03-Synchronization-Mutex-LockGuard-and-Semaphores.md)
- [Thread Utilities & `std::this_thread`](04-Thread-Utilities-and-this-thread-Namespace.md)
- [Thread Pools, Condition Variables & Atomics](07-Thread-Pools-Condition-Variables-and-Atomics.md)
