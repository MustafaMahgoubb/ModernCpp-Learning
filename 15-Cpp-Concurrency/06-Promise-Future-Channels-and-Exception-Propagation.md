---
tags: [cpp, cpp/concurrency, cpp/promise, cpp/future, cpp/exceptions]
aliases: [std::promise, std::exception_ptr, std::make_exception_ptr, std::current_exception, set_value, set_exception, Propagating exceptions across threads]
course: "15 - C++ Concurrency"
videos: "11. Using std::promise; 12. Propagating Exceptions Across Threads"
---

# Promise/Future Channels & Exception Propagation

> [!TIP]
> **TL;DR**: **`std::promise<T>`** and **`std::future<T>`** form a **thread-safe, one-shot communication channel** backed by a heap-allocated **shared state**: the producer writes a value (`set_value()`) or an exception (`set_exception()`) into the `promise` (input end), and the consumer waits and retrieves it via `future.get()` (output end) — with **no manual `mutex` needed**. Uncaught exceptions in a `std::thread` call `std::terminate()`, so `std::promise::set_exception()` + `std::exception_ptr` (or `std::async`, which does it automatically) is the standard way to safely transport exceptions across thread boundaries.

| Endpoint | Role | Key operations | Copyable? |
|---|---|---|---|
| **`std::promise<T>`** | Producer / **input** end | `get_future()`, `set_value(val)`, `set_exception(eptr)` | **No** (move-only; pass via `std::ref` or `std::move`) |
| **`std::future<T>`** | Consumer / **output** end | `get()`, `wait()`, `wait_for()`, `valid()` | **No** (move-only; convert to `shared_future` to copy) |
| **`std::exception_ptr`** | Ref-counted exception handle | `std::current_exception()`, `std::make_exception_ptr(ex)` | **Yes** (works like `shared_ptr` for exceptions!) |

**Contents**
1. The problem: passing data *after* a thread starts, and catching exceptions across threads
2. How the `promise` → shared state → `future` channel works in memory
3. Passing a delayed value with `std::promise::set_value()`
4. Propagating exceptions both ways (`set_exception` & `std::async`)

---

## Part 1: The problem — late data & cross-thread exceptions

Two real-world limitations of basic thread arguments and `try/catch`:
1. **Data isn't ready yet when the thread starts:** Suppose `Operation()` starts early (doing setup work) and needs `count` from `main()` 1 second later. You can't pass `count` as a constructor argument because it doesn't exist yet!
2. **Exceptions don't cross thread stacks:** Each thread has its own stack. If a worker `std::thread` throws an exception that isn't caught inside that thread, C++ immediately calls **`std::terminate()`** — a `try/catch` in `main()` will **never** catch it!

---

## Part 2: In memory — the `promise` / `future` shared state

```text
  PRODUCER THREAD (input end)                        CONSUMER THREAD (output end)
  ┌─────────────────────────┐                        ┌─────────────────────────┐
  │ std::promise<int> prom  │                        │ std::future<int> fut    │
  └────────────┬────────────┘                        └────────────┬────────────┘
               │  set_value(10)                                   │  fut.get()
               │  or set_exception(eptr)                          │  (blocks until ready,
               ▼                                                  ▼   then returns value
        ┌────────────────────────────────────────────────────────────────┐
        │         HEAP SHARED STATE (ref-counted, mutex + CV inside)     │
        │  status: [ NOT_READY  ──►  READY ]                             │
        │  storage: variant<T, std::exception_ptr>                       │
        └────────────────────────────────────────────────────────────────┘
```

- **One-shot only:** You can call `set_value()` or `set_exception()` **at most once** (calling twice throws `std::future_error::promise_already_satisfied`).
- **Broken promise:** If a `std::promise` is destroyed **without** ever calling `set_value()` or `set_exception()`, the waiting `future.get()` does **not** deadlock — it wakes up and throws `std::future_error` (`broken_promise`)!

---

## Part 3: Signaling delayed data with `std::promise`

In Video 11, `main()` starts `Operation()` via `std::async`, sleeps 1 second while computing `count = 10`, and then pushes `10` through `data.set_value(10)`:

```cpp
#include <chrono>
#include <future>
#include <iostream>
#include <thread>

int Operation(std::promise<int>& data) {
    using namespace std::chrono_literals;
    auto f = data.get_future();
    std::cout << "[Task] Waiting for count...\n";
    int count = f.get();                   // blocks until main() calls data.set_value(...)
    std::cout << "[Task] Count acquired: " << count << '\n';

    int sum = 0;
    for (int i = 0; i < count; ++i) {
        sum += i;
        std::this_thread::sleep_for(50ms);
    }
    return sum;
}

int main() {
    using namespace std::chrono_literals;
    std::promise<int> data;
    // promise is non-copyable → pass by std::ref (or get_future() in main and move future in)
    auto result = std::async(std::launch::async, Operation, std::ref(data));

    std::this_thread::sleep_for(1s);
    std::cout << "[main] Setting data in promise...\n";
    data.set_value(10);                    // unblocks Operation()!

    std::cout << "[main] Sum = " << result.get() << '\n';   // prints 45
}
```

> [!TIP]
> Even cleaner than passing `std::ref(data)` (which shares the promise object): call `auto f = data.get_future();` in `main()` and **move `std::move(f)`** into `Operation(std::future<int> f)`! That way `main()` exclusively owns `promise` and the worker exclusively owns `future` — zero shared references!

---

## Part 4: Propagating exceptions across threads

### Direction 1: `main()` → worker via `std::promise::set_exception()`

If `main()` fails to produce the data and throws an exception, catch it, capture it into a **`std::exception_ptr`**, and store it in the promise. When the worker calls `f.get()`, the exact same exception is **rethrown** on the worker's stack!

```cpp
#include <exception>
#include <future>
#include <iostream>
#include <stdexcept>

int Operation(std::promise<int>& data) {
    auto f = data.get_future();
    try {
        int count = f.get();               // rethrows the exception from main()!
        return count * 2;
    } catch (const std::exception& ex) {
        std::cout << "[Task] Caught propagated exception: " << ex.what() << '\n';
        return -1;
    }
}

int main() {
    std::promise<int> data;
    auto result = std::async(std::launch::async, Operation, std::ref(data));

    try {
        throw std::runtime_error("Data not available");
    } catch (...) {
        // std::current_exception() captures the active exception with zero slicing!
        // (Or std::make_exception_ptr(ex) if creating one directly)
        data.set_exception(std::current_exception());
    }
    std::cout << "[main] Worker returned: " << result.get() << '\n';
}
```

Verified output (GCC 11.4.0, 64-bit):
```text
[Task] Caught propagated exception: Data not available
[main] Worker returned: -1
```

> [!NOTE]
> In Video 12, the instructor catches `std::exception& ex` and passes `std::make_exception_ptr(ex)`. Calling **`std::current_exception()`** inside `catch (...)` is even better because it preserves the **exact dynamic exception type** (e.g., `std::runtime_error` instead of slicing it to base `std::exception`)!

### Direction 2: worker → `main()` (automatic with `std::async`!)
When a task launched by **`std::async`** throws an exception, the runtime **automatically** catches it, stores it in the internal promise via `set_exception()`, and rethrows it when `main()` calls `result.get()`:

```cpp
auto fut = std::async(std::launch::async, []() -> int {
    throw std::runtime_error("Worker failed!");
});
try {
    int v = fut.get();   // rethrows "Worker failed!" on main()'s stack!
} catch (const std::runtime_error& e) {
    std::cout << "main caught: " << e.what() << '\n';
}
```

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Calling `prom.set_value()` twice (or `set_value` then `set_exception`) | Throws `std::future_error` (`promise_already_satisfied`). Promises are strictly one-shot; use a queue + `condition_variable` for streams of values. |
| Destroying a `std::promise` without setting a value or exception | Waiting `future.get()` throws `std::future_error` (`broken_promise`). Always fulfill the promise on every code path. |
| Calling `prom.get_future()` twice | Throws `std::future_error` (`future_already_retrieved`). Call `get_future()` once, then `.share()` if multiple readers need it. |
| Using `make_exception_ptr(ex)` on a `catch (std::exception& ex)` reference | **Slices** derived exceptions (`std::runtime_error` → `std::exception`)! Use `std::current_exception()` inside `catch (...)` instead. |
| Trying to copy a `std::promise` into `std::thread` or `std::async` | `std::promise` is move-only. Pass `std::move(prom)` (or move `prom.get_future()` to the consumer). |

---

## Summary

- `std::promise` (producer) + `std::future` (consumer) provide a **one-shot, thread-safe value/exception channel** with no manual mutex.
- `set_value()` delivers a result; `set_exception(std::current_exception())` transports an exception across thread stacks to be rethrown on `future.get()`.
- `std::async` creates this promise/future pair automatically behind the scenes.

---

## Check yourself

<details><summary>1. What happens to a waiting `future.get()` if the `std::promise` is destroyed before `set_value()` or `set_exception()` is called?</summary>

It does **not** hang forever — `future.get()` wakes up and throws `std::future_error` with error code `std::future_errc::broken_promise`.

</details>

<details><summary>2. Why is `std::current_exception()` preferred over `std::make_exception_ptr(ex)` inside a `catch (const std::exception& ex)` block?</summary>

`make_exception_ptr(ex)` copies the static type `std::exception`, **slicing** off any derived type like `std::runtime_error` or `std::out_of_range`. `std::current_exception()` captures the true dynamic exception object without slicing.

</details>

<details><summary>3. Can you reuse a single `std::promise<int>` to send 10 values in a loop?</summary>

**No.** A `std::promise` / `std::future` pair is strictly **one-shot** — calling `set_value()` a second time throws `std::future_error`. For multi-message communication, use a thread-safe queue with `std::mutex` + `std::condition_variable`.

</details>

---

## Interview questions

<details><summary>1. What happens if an exception escapes a `std::thread` vs. a `std::async` task?</summary>

In a raw `std::thread`, an uncaught exception immediately invokes **`std::terminate()`** and aborts the process. In `std::async`, the runtime catches the exception into an internal `std::promise` via `set_exception()` and rethrows it in whichever thread calls `future.get()`.

</details>

<details><summary>2. How does `std::promise` communicate safely with `std::future` even if one is destroyed before the other?</summary>

Both hold a reference-counted pointer to a heap-allocated **shared state** (containing internal synchronization + storage for `T` or `std::exception_ptr`). The shared state stays alive until **both** the `promise` and the `future` (or all `shared_future`s) have released it.

</details>

<details><summary>3. What is `std::packaged_task`, and how does it relate to `std::promise` and `std::async`?</summary>

`std::packaged_task<R(Args...)>` wraps any callable so that calling it automatically stores its return value (or exception) into an attached `std::future<R>` — without launching a thread itself. It is the exact building block used to submit tasks that return futures into a **Thread Pool**!

</details>

<details><summary>4. How can you use `std::promise<void>` as a one-time thread synchronization barrier?</summary>

Create `std::promise<void> ready; auto sig = ready.get_future().share();`. Multiple worker threads block on `sig.wait()`. When initialization finishes, the main thread calls `ready.set_value();`, waking **all** waiting workers simultaneously with a happens-before memory barrier.

</details>

---

## Related

- [Passing Arguments to Threads & `std::ref`](02-Passing-Arguments-and-std-ref.md)
- [Task-Based Concurrency: `std::async` & `std::future`](05-Task-Based-Concurrency-async-and-future.md)
- [Thread Pools, Condition Variables & Atomics](07-Thread-Pools-Condition-Variables-and-Atomics.md)
- [Exception Handling](../10-Exception-Handling/README.md)
