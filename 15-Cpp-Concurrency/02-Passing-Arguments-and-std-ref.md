---
tags: [cpp, cpp/concurrency, cpp/thread, cpp/ref]
aliases: [std::ref, std::cref, std::reference_wrapper, Passing arguments to std::thread, Decay copy]
course: "15 - C++ Concurrency"
videos: "3. Passing Arguments To Threads"
---

# Passing Arguments to Threads & `std::ref`

> [!TIP]
> **TL;DR**: Even if your thread function takes a reference (`const String&` or `int&`), `std::thread(fn, arg)` **always copies (decay-copies) `arg` by value** into internal thread storage first — because `std::thread`'s constructor is a variadic template that does not know `fn`'s parameter types, and copying protects the child thread from dangling references if the parent's stack unwinds. **`std::ref(x)` / `std::cref(x)`** solves this by wrapping `&x` inside a tiny copyable **`std::reference_wrapper<T>`** (8 bytes), which copies the *pointer* instead of the object and implicitly converts back to `T&` inside the child thread.

| Call style | Objects constructed | Does worker see/mutate caller's `obj`? | Compiles for `T&`? | Compiles for `const T&`? |
|---|---|---|---|---|
| Normal call: `Fn(obj)` | **1** (no copy) | Yes | Yes | Yes |
| `std::thread(Fn, obj)` | **2** (1 extra copy!) | **No** (sees copy!) | **Compile error!** | Yes (silently copies!) |
| `std::thread(Fn, std::ref(obj))` | **1** (zero copy) | **Yes** | Yes | Yes |
| `std::thread(Fn, std::cref(obj))` | **1** (zero copy) | Read-only view | No (`const`) | Yes |

**Contents**
1. The mystery: why `std::thread(Download, file)` copies even when `Download` takes `const String&`
2. Under the hood: how `std::thread`'s constructor actually passes arguments
3. How `std::ref` / `std::cref` (`std::reference_wrapper`) solves it
4. Simple 3-way comparison: Normal call vs. `std::thread` vs. `std::thread` + `std::ref`

---

## Part 1: The mystery — why did the copy constructor run?

In Video 3, the course creates a logging `String` class and passes `file` to `Download(const String& file)`:

```cpp
class String {
public:
    String()              { std::cout << "  String()\n"; }
    String(const String&) { std::cout << "  String(const String&) [COPY]\n"; }
    ~String()             { std::cout << "  ~String()\n"; }
};

void Download(const String& file) { /* ... */ }

int main() {
    String file;
    std::thread t(Download, file);    // Download takes const String&, YET...
    t.join();
}
```

Verified output (GCC 11.4.0, 64-bit):
```text
  String()
  String(const String&) [COPY]   ◄── WHY?! Download takes const String&!
  ~String()
  ~String()
```

Two `String` objects were constructed and destroyed! Even more surprising: if you change the parameter to **non-const** `void Increment(int& x)` and write `std::thread t(Increment, counter);`, it **doesn't even compile**!

---

## Part 2: Under the hood — why `std::thread` ALWAYS copies first

Think about what happens at the moment `std::thread t(Download, file);` runs on the **main thread**:
1. `std::thread`'s constructor is a **variadic template**:
   ```cpp
   template<class Function, class... Args>
   explicit thread(Function&& f, Args&&... args);
   ```
   It does **not** inspect `Function`'s signature while copying arguments.
2. Remember: `std::thread`'s constructor **returns immediately** — often *before* the new OS thread has even started executing! If `std::thread` silently stored references to `main()`'s local variables, any detached thread or early return would immediately cause **dangling-reference Undefined Behavior**.
3. Therefore, by design in the C++ standard, `std::thread`'s constructor **decay-copies** every argument into a heap-allocated tuple owned by the new thread, and then invokes `fn(std::move(tuple_arg)...)` as **rvalues** inside the new thread:

```text
  MAIN THREAD STACK                   HEAP (thread's private tuple)      CHILD THREAD
  ┌──────────────────┐                ┌──────────────────────────┐
  │ String file;     │── COPY ctor ──►│ String file_copy (rvalue)│──────► Download(const String& f)
  └──────────────────┘                └──────────────────────────┘        ▲
                                                                          │
                                       const String& CAN bind to an rvalue!
                                       (so it compiles — and silently copies!)

  What if fn takes NON-CONST int& x?
  ┌──────────────────┐                ┌──────────────────────────┐
  │ int counter = 10;│── COPY ───────►│ int copy (rvalue)        │── ✗ ──► Increment(int& x)
  └──────────────────┘                └──────────────────────────┘         COMPILE ERROR!
                                                                           (non-const int& cannot
                                                                            bind to an rvalue!)
```

That explains **both** mysteries in one picture:
- For `const String&`: the rvalue copy inside the thread's tuple **binds to `const String&`**, so it compiles — silently making a 2nd object!
- For `int&`: the rvalue copy **cannot bind to non-const `int&`**, so the compiler rejects it!

---

## Part 3: How `std::ref` / `std::cref` solves the problem

`std::ref(file)` (`<functional>`) returns a tiny wrapper object **`std::reference_wrapper<String>`** (just 8 bytes — it literally stores a `String*` pointer inside!).

Look what happens when `std::thread` copies that wrapper:

```text
  MAIN THREAD STACK                    HEAP (thread's tuple)               CHILD THREAD
  ┌──────────────────┐                 ┌─────────────────────────────┐
  │ String file;     │◄─────────┐      │ reference_wrapper<const Str>│
  └──────────────────┘          │      │   T* ptr = &file            │───► implicitly converts
  std::cref(file)               └──────┤   (only 8-byte ptr copied!) │     to const String&!
                                       └─────────────────────────────┘          │
                                                                                ▼
                                                                    Download(const String& f)
                                                                    (points directly to main's file!
                                                                     ZERO String copies!)
```

### Verified examples (GCC 11.4.0, 64-bit)

```cpp
// 1. Read-only reference: use std::cref
String file;
std::thread t1(Download, std::cref(file));
t1.join();
// Output:
//   String()
//   ~String()      ◄── ONLY 1 object! Zero copies!

// 2. Mutable reference: use std::ref
void Increment(int& x) { ++x; }

int counter = 10;
std::thread t2(Increment, std::ref(counter));
t2.join();
// counter is now 11!
```

---

## Part 4: Simple side-by-side comparison

Compare the three cases with a single `String file;` object:

```text
  CASE 1 — Normal function call (same thread)
  ──────────────────────────────────────────────────────────
  Download(file);
  • Passes address of `file` directly.
  • Objects constructed: 1
  • Works for both `String&` and `const String&`.

  CASE 2 — std::thread WITHOUT std::ref / std::cref
  ──────────────────────────────────────────────────────────
  std::thread t(Download, file);
  • std::thread copies `file` into thread-owned storage FIRST.
  • Objects constructed: 2  (original + hidden copy!)
  • `const String&` silently binds to the copy (wasteful!).
  • `String&` fails to compile!

  CASE 3 — std::thread WITH std::ref / std::cref
  ──────────────────────────────────────────────────────────
  std::thread t(Download, std::cref(file));   // or std::ref(file)
  • std::thread copies an 8-byte pointer wrapper (reference_wrapper).
  • Objects constructed: 1  (ZERO copies of String!)
  • Worker accesses caller's ORIGINAL `file` directly.
  • Caller MUST keep `file` alive until `t.join()` finishes!
```

### Rule of thumb for passing arguments to `std::thread` (and `std::async`)
- **Want the thread to own its own copy?** Pass by value (`std::thread(fn, obj)`) — or **move** it (`std::thread(fn, std::move(obj))`) for move-only types like `std::unique_ptr` or `std::promise`.
- **Want the thread to read/mutate caller's object without copying?** Wrap with **`std::ref(obj)`** (mutable) or **`std::cref(obj)`** (const) — and **guarantee** `obj` outlives `t.join()`!
- **Need to return a value from a thread?** `std::thread` discards the callable's return value; either pass an output parameter via `std::ref(result)` or use **`std::async` / `std::future`** (see [Task-Based Concurrency](05-Task-Based-Concurrency-async-and-future.md)).

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Passing `std::ref(localVar)` to a `detach()`ed thread | `localVar` dies when the caller returns → dangling pointer in the child thread! Only use `std::ref` with `join()`ed threads whose lifetime is strictly shorter than `localVar`. |
| Passing a C-string `char buf[64]` to `void fn(const std::string& s)` via `std::thread(fn, buf)` | `std::thread` decay-copies the **pointer** `const char*`, NOT a `std::string`! If `buf` goes out of scope before the child converts it, UB! Pass `std::string(buf)` explicitly. |
| Passing a `std::unique_ptr` without `std::move` | Fails to compile because `std::thread` tries to copy arguments. Use `std::thread(fn, std::move(ptr))`. |
| Expecting `std::thread(fn, file)` to skip copying because `fn` takes `const T&` | `std::thread` always decay-copies unless wrapped in `std::cref(file)` or `std::ref(file)`. |

---

## Summary

- `std::thread`'s variadic constructor **always decay-copies** arguments into internal thread storage and forwards them as **rvalues** to the callable.
- That is why `const T&` silently makes a 2nd copy and `T&` fails to compile without `std::ref`.
- `std::ref(x)` / `std::cref(x)` wraps `&x` in a copyable `std::reference_wrapper<T>` so zero copies of `x` occur and the child thread receives a true reference to the caller's object.
- Always ensure any object passed via `std::ref`/`std::cref` outlives the thread (`join()` before it goes out of scope).

---

## Check yourself

<details><summary>1. Why does `std::thread t(fn, x);` fail to compile when `fn` is `void fn(int& x)`, but compiles (and copies!) when `fn` is `void fn(const String& s)`?</summary>

`std::thread` decay-copies its arguments into an internal tuple and invokes `fn` with **rvalue** references to those copies. A non-const lvalue reference (`int&`) cannot bind to an rvalue (compile error), whereas a `const` lvalue reference (`const String&`) *can* bind to an rvalue (compiles, binding to the hidden copy).

</details>

<details><summary>2. What is the return type of `std::ref(x)`, and how does it avoid copying `x`?</summary>

It returns `std::reference_wrapper<T>`, a lightweight class holding a raw `T*` pointer to `x`. `std::thread` copies the 8-byte wrapper (just copying the pointer), and when `fn` is invoked, `reference_wrapper<T>` implicitly converts back to `T&`.

</details>

<details><summary>3. How do you transfer ownership of a `std::unique_ptr<int> p` into a new `std::thread`?</summary>

Use `std::move(p)`: `std::thread t(fn, std::move(p));`. Since `unique_ptr` is non-copyable, `std::thread` moves it into its internal tuple and then moves it into `fn`.

</details>

---

## Interview questions

<details><summary>1. Why did the C++ standard design `std::thread` to copy arguments by default instead of forwarding references directly?</summary>

Safety by default. Because `std::thread`'s constructor returns before the child thread necessarily begins executing (and the thread may even be detached), silently forwarding references to local variables on the parent's stack would create hidden dangling references everywhere. Forcing explicit `std::ref`/`std::cref` makes shared-reference lifetimes visible and intentional at the call site.

</details>

<details><summary>2. Spot the bug: `void Start() { char buf[32] = "hello"; std::thread t(ProcessString, buf); t.detach(); }` where `void ProcessString(const std::string& s)`.</summary>

`std::thread` decay-copies `buf` as a **`const char*` pointer**, NOT as a `std::string`. The conversion to `std::string` happens *inside* the new thread — by which time `Start()` may have already returned and destroyed `buf`, causing Undefined Behavior! Fix: explicitly construct `std::string(buf)` at the call site: `std::thread t(ProcessString, std::string(buf));`.

</details>

<details><summary>3. How do you launch a class member function `void Worker::Run(int n)` on a `std::thread`?</summary>

Pass the member function pointer, the object pointer (or `std::ref(obj)` / `std::shared_ptr`), and the arguments:
```cpp
Worker w;
std::thread t(&Worker::Run, &w, 42);
t.join();
```

</details>

<details><summary>4. Does `std::async` behave the same way as `std::thread` when passing arguments by reference?</summary>

Yes! `std::async` also decay-copies all arguments by default, so you must use `std::ref` / `std::cref` to pass by reference (or `std::move` for move-only types like `std::promise`).

</details>

---

## Related

- [Concurrency Basics & Thread Lifecycle (`join` vs. `detach`)](01-Concurrency-Basics-and-Thread-Lifecycle.md)
- [Synchronization: `mutex`, `lock_guard` & Semaphores](03-Synchronization-Mutex-LockGuard-and-Semaphores.md)
- [Task-Based Concurrency: `std::async` & `std::future`](05-Task-Based-Concurrency-async-and-future.md)
- [Promise/Future Channels & Exception Propagation](06-Promise-Future-Channels-and-Exception-Propagation.md)
