---
tags: [cpp, cpp/concurrency, cpp/async, cpp/future]
aliases: [std::async, std::future, Launch policies, std::launch::async, std::launch::deferred, wait_for, wait_until, future_status]
course: "15 - C++ Concurrency"
videos: "7. Task Based Concurrency - Part I; 8. Task Based Concurrency - Part II; 9. Launch Policies; 10. std::future Wait Functions"
---

# Task-Based Concurrency: `std::async` & `std::future`

> [!TIP]
> **TL;DR**: **`std::async`** (`<future>`) is C++'s **high-level, task-based** alternative to `std::thread`: instead of managing OS threads and manual output variables, you launch a **task** and receive a **`std::future<R>`** representing its eventual return value (or exception). Pass **`std::launch::async`** to guarantee a new thread (default policy lets the runtime defer execution!), always **store** the returned `std::future` (otherwise its temporary destructor blocks immediately!), and use **`wait_for()` / `wait_until()`** to poll progress without freezing the calling thread.

| Dimension | Low-level (`std::thread`) | High-level (`std::async` + `std::future`) |
|---|---|---|
| Abstraction | Manages an OS thread directly | Runs a **task** (runtime manages the thread) |
| Returning a value | Awkward (must use `std::ref(out)` + `mutex`) | Natural: just `return result;` → `fut.get()` |
| Uncaught exception | Calls `std::terminate()` (crashes!) | Captured in shared state → rethrown on `fut.get()`! |
| Thread oversubscription | Easy to spawn too many threads | Runtime can reuse a thread pool (platform-dependent) |
| Argument passing | Decay-copies (needs `std::ref` for refs) | Decay-copies (also needs `std::ref` for refs) |

**Contents**
1. The problem: `std::thread` can't return values or propagate exceptions cleanly
2. `std::async` & `std::future` — and the temporary-future trap
3. Launch policies: `std::launch::async` vs. `std::launch::deferred`
4. Non-blocking polling with `wait()`, `wait_for()`, and `wait_until()`

---

## Part 1: The problem — getting a result back from `std::thread`

With `std::thread`, if a worker computes `int sum = Operation(10);`, `std::thread` **discards the return value**. You have to create a shared variable, pass it via `std::ref`, guard it with a `mutex`, join the thread, and manually catch/store any exception so it doesn't crash the process.

`std::async` eliminates all of that boilerplate by pairing your task with a **`std::future<T>`**:

```text
  main thread                                    worker thread (managed by std::async)
  ───────────                                    ─────────────────────────────────────
  auto fut = std::async(launch::async, Op, 10); ──► runs Operation(10)
  // ... do other work concurrently ...                 │
  int sum = fut.get();   ◄─── [ shared state ] ◄────────┴── return 45;
  (blocks until ready,
   moves value out,
   destroys shared state)
```

---

## Part 2: Using `std::async` & the temporary-future trap

### Example

```cpp
#include <chrono>
#include <future>
#include <iostream>
#include <thread>

int Operation(int count) {
    using namespace std::chrono_literals;
    int sum = 0;
    for (int i = 0; i < count; ++i) {
        sum += i;
        std::this_thread::sleep_for(300ms);
    }
    return sum;
}

int main() {
    // MUST store the returned std::future in a variable!
    std::future<int> result = std::async(std::launch::async, Operation, 10);
    std::cout << "main() continues running concurrently...\n";

    if (result.valid()) {
        int sum = result.get();    // blocks until Operation() finishes; returns 45
        std::cout << "Sum = " << sum << '\n';
        // result.valid() is now FALSE — calling get() a second time throws std::future_error!
    }
}
```

### The temporary `std::future` trap (Video 7!)
If you ignore the return value of `std::async`:

```cpp
std::async(std::launch::async, Operation, 10);   // BUG! Runs SYNCHRONOUSLY!
```

Why? The temporary `std::future<int>` returned by `std::async` is **destroyed at the semicolon `;`**. Unlike ordinary `std::future`s, the destructor of the last `std::future` referring to a shared state created by `std::async` **blocks until the async task finishes**! So discarding the return value silently turns your async call into a blocking synchronous call.

---

## Part 3: Launch policies (`async` vs. `deferred`)

`std::async` has two launch policy flags:

| Policy | Behavior | When task actually runs |
|---|---|---|
| `std::launch::async` | **Forces** a separate thread (throws `std::system_error` if OS cannot create one) | Immediately on background thread |
| `std::launch::deferred` | **Lazy synchronous execution** (no new thread created) | Inside caller's thread when `.get()` or `.wait()` is called (if never called, task **never runs**!) |
| Omitted (default) | `std::launch::async \| std::launch::deferred` | **Implementation-defined!** Runtime may run async OR defer! |

```text
  std::launch::async:
  main:   [async()]──[sleep 1s / other work]──[fut.get()]──► got 45
               │                                   ▲
  worker:      └──[Operation() runs in parallel]───┘

  std::launch::deferred:
  main:   [async()]──[sleep 1s / other work]──[fut.get() → runs Operation() HERE!]──► got 45
          (NO worker thread created at all!)
```

**Best practice:** Always pass **`std::launch::async`** explicitly when you truly require concurrent execution — never rely on the default policy if your code assumes background progress (e.g., before calling `wait_for()`).

---

## Part 4: `std::future` wait functions (`wait`, `wait_for`, `wait_until`)

- **`fut.wait()`**: Blocks until the shared state is ready, **without** consuming/destroying it (`fut.valid()` stays `true` so you can call `fut.get()` later).
- **`fut.wait_for(duration)`**: Waits up to `duration` and returns a **`std::future_status`** enum so the main thread can keep updating a UI or doing work while polling!
- **`fut.wait_until(time_point)`**: Waits until an absolute clock deadline (`steady_clock::now() + 1s`) and returns `std::future_status`.

| `std::future_status` value | Meaning |
|---|---|
| `std::future_status::ready` | Result (or exception) is ready — `fut.get()` will return immediately |
| `std::future_status::timeout` | Wait expired while task is still running — do other work and check again |
| `std::future_status::deferred` | Task is lazy-deferred — won't run until you explicitly call `wait()` or `get()` |

### Example: non-blocking polling loop (verified on GCC 11.4.0)

```cpp
using namespace std::chrono_literals;
auto f = std::async(std::launch::async, Operation, 10);

while (f.valid()) {
    auto status = f.wait_for(100ms);
    if (status == std::future_status::ready) {
        std::cout << "Done! Sum = " << f.get() << '\n';   // prints 45; valid() → false
        break;
    } else if (status == std::future_status::timeout) {
        std::cout << "Still working...\n";
    } else if (status == std::future_status::deferred) {
        std::cout << "Task is deferred; calling get() synchronously...\n";
        std::cout << "Sum = " << f.get() << '\n';
        break;
    }
}
```

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Calling `std::async(fn)` without storing the returned `std::future` | Temporary `~future()` blocks at `;`, making the call synchronous! Always store the future. |
| Calling `fut.get()` twice on the same `std::future` | First `get()` consumes & destroys the shared state; second throws `std::future_error`! Use `std::shared_future` if multiple readers need the result. |
| Polling `wait_for()` in a `while` loop on a default-policy `std::async` | If the runtime chose `deferred`, `wait_for()` returns `future_status::deferred` forever → infinite loop! Always pass `std::launch::async` or handle the `deferred` branch. |
| Passing a reference to `std::async(fn, obj)` without `std::ref` | Just like `std::thread`, `std::async` decay-copies arguments. Wrap references in `std::ref(obj)` / `std::cref(obj)`. |

---

## Summary

- `std::async` runs a task and returns a `std::future<R>` to fetch its return value or rethrow its exception via `get()`.
- Always **store** the returned `std::future` and pass **`std::launch::async`** explicitly when you require parallel execution.
- `get()` can only be called **once** (check `valid()` first; use `std::shared_future` for multi-reader results).
- Use `wait_for(duration)` / `wait_until(time_point)` to poll without freezing the calling thread.

---

## Check yourself

<details><summary>1. Why does `std::async(std::launch::async, LongTask);` (ignoring the return value) block the main thread?</summary>

The temporary `std::future` returned by `std::async` is destroyed immediately at the end of the statement (`;`), and the destructor of a future associated with `std::async` **blocks until the background task completes**.

</details>

<details><summary>2. What happens if you call `fut.get()` twice on a `std::future<int>`?</summary>

The first `get()` retrieves (moves) the value and destroys the shared state (`fut.valid()` becomes `false`). The second `get()` throws **`std::future_error`** (`no_state`). Use `std::shared_future` if multiple callers need to read the result.

</details>

<details><summary>3. When does a task launched with `std::launch::deferred` actually execute?</summary>

Only when the caller invokes **`.get()`** or **`.wait()`** on its `std::future` — and it executes **synchronously on the caller's own thread** (never spawning a new thread).

</details>

---

## Interview questions

<details><summary>1. Why is `std::async` often preferred over raw `std::thread` for one-off asynchronous computations?</summary>

`std::async` provides built-in return-value delivery (`future::get()`), automatic cross-thread exception propagation (no `std::terminate()` crash on uncaught worker exceptions), RAII cleanup without manual `join()` boilerplate, and lets the standard library runtime manage thread creation/pooling (e.g., MSVC's thread pool).

</details>

<details><summary>2. Why should you be careful with the default launch policy of `std::async`?</summary>

The default policy is `std::launch::async | std::launch::deferred`, meaning the implementation is free to defer execution lazily. That makes it unpredictable whether the task is actually running in parallel, can break `wait_for()` loops that expect `ready`, and affects `thread_local` variables (which would belong to whichever thread calls `get()`). Explicitly pass `std::launch::async` when parallelism is required.

</details>

<details><summary>3. What is `std::shared_future`, and when do you use it instead of `std::future`?</summary>

`std::future` is **move-only** and single-use (`get()` moves the value out once). `std::shared_future` (created via `fut.share()`) is **copyable** and lets **multiple threads** safely call `.get()` on the same shared state concurrently (getting a `const T&` reference).

</details>

<details><summary>4. Does `std::async` on GCC libstdc++ use a thread pool?</summary>

No — on GCC libstdc++ and Clang libc++, `std::launch::async` typically spawns a fresh OS thread per call (whereas MSVC's STL dispatches onto the Windows thread pool). For high-frequency small tasks on Linux, build or use a dedicated **Thread Pool** (see [Thread Pools, Condition Variables & Atomics](07-Thread-Pools-Condition-Variables-and-Atomics.md)).

</details>

---

## Related

- [Concurrency Basics & Thread Lifecycle (`join` vs. `detach`)](01-Concurrency-Basics-and-Thread-Lifecycle.md)
- [Passing Arguments to Threads & `std::ref`](02-Passing-Arguments-and-std-ref.md)
- [Promise/Future Channels & Exception Propagation](06-Promise-Future-Channels-and-Exception-Propagation.md)
- [Thread Pools, Condition Variables & Atomics](07-Thread-Pools-Condition-Variables-and-Atomics.md)
