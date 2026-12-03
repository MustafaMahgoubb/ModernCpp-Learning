---
tags: [cpp, cpp/exceptions, cpp/raii]
aliases: [Constructor exceptions, Destructor exceptions, Partial construction, Double exception terminate]
course: "10 - Exception Handling"
videos: "5. Exception Handling - Part V (Constructor & Destructor)"
---

# Exceptions in Constructors & Destructors

> [!TIP]
> **TL;DR**: Constructors have no return value, so **throwing an exception is the standard way to report construction failure**. When a constructor throws, the class's **destructor does NOT run** (the object never finished constructing), but every already-constructed base class and member object *is* destroyed automatically — so store resources in RAII members (`std::unique_ptr`, `std::vector`, `std::string`), never raw pointers. Conversely, **destructors must never let exceptions escape**: destructors are implicitly `noexcept` since C++11, and throwing during stack unwinding immediately calls `std::terminate()`.

| Context | Should it throw? | What C++ does if it throws |
|---|---|---|
| **Constructor** | **Yes** (when invariants cannot be established) | Destroys already-constructed bases/members in reverse order; skips `~Class()`; frees `new` memory if heap-allocated |
| **Destructor** | **No** (catch & handle internally) | Immediately calls `std::terminate()` (implicitly `noexcept` in C++11, and fatal during stack unwinding) |

**Contents**
1. The problem: leaking resources when a constructor throws
2. Partial construction in memory (and the RAII fix)
3. The problem: throwing from a destructor
4. Safe patterns for destructors and cleanup

---

## Part 1: The problem — leaking resources when a constructor throws

A constructor cannot return an error code. If acquiring a resource fails partway through `Test::Test()`, throwing is the only way to prevent callers from receiving a half-initialized zombie object.

Look what goes wrong when `Test` owns **raw pointers** alongside a value member `B`:

```cpp
#include <iostream>
#include <stdexcept>

class A {
public:
    A()  { std::cout << "A()\n"; }
    ~A() { std::cout << "~A()\n"; }
};

class B {
public:
    B()  { std::cout << "B()\n"; }
    ~B() { std::cout << "~B()\n"; }
};

class Test {
    A*    pA{};
    B     b{};
    int*  pInt{};
    char* pStr{};
    int*  pArr{};
public:
    Test() {
        std::cout << "Test(): Acquire resources\n";
        pA   = new A;
        pInt = new int;
        throw std::runtime_error("Failed to initialize"); // imagine new char[1000] failed
        pStr = new char[1000];
        pArr = new int[50000];
    }
    ~Test() {
        std::cout << "~Test(): Release resources\n";
        delete pA;
        delete pInt;
        delete[] pStr;
        delete[] pArr;
    }
};
```

Output when constructing `Test t;` inside `try`/`catch`:
```text
B()
Test(): Acquire resources
A()
~B()
Failed to initialize
```

Look closely at what is **missing**:
- `~Test()` **did NOT run**! Because `Test::Test()` threw before finishing, C++ considers the `Test` object to have never existed.
- `~B()` **DID run** because `b` was a fully constructed member object before `Test`'s body threw.
- `~A()` **did NOT run**, and both `pA` and `pInt` are **leaked** on the heap!

---

## Part 2: Partial construction in memory (and the RAII fix)

### How C++ rolls back a failed constructor

When an exception escapes a constructor body (or member initializer list), C++ guarantees:
1. Every **base subobject** and **data member** whose own constructor already completed is destroyed in exact **reverse order of declaration**.
2. The failing class's own **destructor does NOT execute** (otherwise it might touch uninitialized members like `pStr`/`pArr`).
3. If the object was allocated with `new Test`, C++ automatically calls `operator delete` to free the raw memory of the `Test` shell itself — **but** not anything the constructor allocated inside raw pointer members.

```
  Test construction timeline (with raw pointers)
  ──────────────────────────────────────────────
  1. pA   (raw ptr) initialized to nullptr
  2. b    (class B) ──► B() completes
  3. pInt, pStr, pArr initialized to nullptr
  4. Test() body runs:
       pA = new A;    ──► A() runs on heap
       pInt = new int;
       throw runtime_error(...)  ◄── THROW!
  5. Rollback (reverse member declaration order):
       pArr, pStr, pInt (raw ptrs → trivial, NO delete!) ❌ pInt LEAKED
       b                ──► ~B() runs                    ✅
       pA               (raw ptr  → trivial, NO delete!) ❌ A LEAKED
       ~Test()          ──► SKIPPED (object never finished)
```

### The fix: replace raw pointer members with RAII members

When every resource belongs to its own RAII member (`std::unique_ptr`, `std::string`, `std::vector`), C++'s automatic member rollback cleans up **everything** with zero manual `delete` code:

```cpp
#include <iostream>
#include <memory>
#include <stdexcept>
#include <string>
#include <vector>

class Test {
    std::unique_ptr<A>   pA{};
    B                    b{};
    std::unique_ptr<int> pInt{};
    std::string          str{};
    std::vector<int>     arr{};
public:
    Test() {
        std::cout << "Test(): Acquire resources\n";
        pA = std::make_unique<A>();
        throw std::runtime_error("Failed to initialize");
    }
    ~Test() {
        std::cout << "~Test(): Release resources\n";
    }
};
```

Verified output (MSVC 64-bit, `/std:c++17`):
```text
B()
Test(): Acquire resources
A()
~B()
~A()
Caught: Failed to initialize
```

Notice the exact destruction order! Members were declared in order `pA`, `b`, `pInt`, `str`, `arr`. Rollback destroys them in reverse declaration order: `arr` → `str` → `pInt` → **`~B()`** → **`~pA()` (which calls `~A()`)**. `~Test()` still does not run, yet **zero memory leaks**!

> [!NOTE]
> Even better: prefer **member initializer lists** (`Test() : pA(std::make_unique<A>()) {}`) over calling `pA.reset(new A)` inside the constructor body, and prefer `std::make_unique<A>()` over raw `new A`.

---

## Part 3: The problem — throwing from a destructor

Now suppose `Test` succeeds in construction, and `~Test()` throws an exception:

```cpp
class Test {
public:
    Test()  { std::cout << "Test()\n"; }
    ~Test() {
        std::cout << "~Test()\n";
        throw std::runtime_error("Cleanup failed"); // ❌ FATAL!
    }
};

int main() {
    try {
        Test t;
        throw std::runtime_error("Work failed");    // exception #1 starts stack unwinding
    }                                               // ~Test() runs during unwinding → exception #2!
    catch (const std::runtime_error& ex) {
        std::cout << ex.what() << '\n';
    }
}
```

### Why the program immediately aborts (`std::terminate()`)

There are **two independent reasons** this crashes:
1. **Double active exception during stack unwinding (all C++ standards):** While exception #1 (`"Work failed"`) is actively unwinding the stack, `~Test()` runs and emits exception #2 (`"Cleanup failed"`). C++ cannot propagate two simultaneous exceptions up the stack, so it immediately calls `std::terminate()` → `abort()`.
2. **Implicit `noexcept(true)` on destructors (since C++11):** Even if *no* other exception was in flight (normal scope exit!), destructors are implicitly `noexcept(true)` in C++11 and later — so **any** exception escaping a destructor calls `std::terminate()` immediately!

```
  throw "Work failed" (Exception #1 active)
        │
        ▼ stack unwinding enters ~Test()
  ~Test() executes: throw "Cleanup failed" (Exception #2!)
        │
        ▼
  std::terminate() ──► std::abort() (CRASH — catch block NEVER reached)
```

---

## Part 4: Safe patterns for destructors and cleanup

If cleanup inside a destructor can fail (e.g., flushing a file, closing a socket, committing a transaction):
1. **Swallow and log inside the destructor** so no exception ever escapes:

```cpp
~FileHandle() noexcept {
    try {
        flush_and_close();
    } catch (const std::exception& ex) {
        log_error(ex.what()); // never rethrow!
    } catch (...) {
        // swallow so std::terminate() is never triggered
    }
}
```

2. **Two-phase close for critical errors:** Provide an explicit `close()` / `commit()` member function that **can** throw (so callers who care about flush errors call `file.close()` explicitly), and have the destructor act as a non-throwing safety net if the caller forgot or an exception unwound the stack.

<details><summary><b>Extra: delegating constructors and function-try-blocks</b></summary>

- **Delegating constructors (C++11):** Once the *target* constructor finishes, the object is considered completely constructed — so if the *delegating* constructor's body later throws, **`~Class()` WILL run**!
- **Function-try-block on a constructor** (`Test() try : member(init) { ... } catch (...) { log(); }`): catches exceptions thrown from member initializers, but a constructor's function-try-block **always automatically re-throws** at the end of its `catch` (you cannot silently swallow a failed construction and produce a broken object).

</details>

<details><summary><b>Real scenario: hardware peripheral wrapper in an embedded/Linux driver</b></summary>

A `CanChannel` class opens a Linux SocketCAN file descriptor and maps a ring buffer in its constructor. Wrapping each resource in its own tiny RAII member (`UniqueFd` and `MappedBuffer`) guarantees that if `mmap()` fails and throws, `UniqueFd`'s destructor automatically `close()`s the socket without leaking a file descriptor. In `~CanChannel()`, any `close()` error is logged rather than thrown so stack unwinding during a comms fault never aborts the daemon.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Class owns multiple raw pointers allocated in the constructor | Wrap every single resource in its own RAII member (`unique_ptr`, `vector`, custom handle) — Rule of Zero |
| Assuming `~Class()` runs when `Class()` throws | Remember `~Class()` is skipped on constructor failure; only already-constructed bases and members are destroyed |
| Throwing an exception from a destructor | Catch and handle/log inside the destructor; expose an explicit throwing `close()` / `flush()` method if callers must react to errors |
| Marking a destructor `noexcept(false)` to allow throwing | Dangerous — if that object is ever destroyed during stack unwinding or inside a `std::vector`, `std::terminate()` still fires |

---

## Summary

- Throwing from a **constructor** is the idiomatic way to prevent half-initialized objects.
- When a constructor throws, `~Class()` does **not** run, but completed bases and members are destroyed in reverse order — making RAII members mandatory for leak-free classes.
- **Destructors** are implicitly `noexcept(true)` since C++11 and may run during stack unwinding; never let an exception escape a destructor.

---

## Check yourself

<details><summary>1. In <code>class Test { std::unique_ptr&lt;A&gt; pA; B b; };</code>, why did <code>~B()</code> run before <code>~A()</code> when <code>Test::Test()</code> threw?</summary>

Members are always destroyed in **reverse order of declaration** in the class definition (not the order in which `pA` was assigned in the constructor body). `b` was declared after `pA`, so `~B()` runs before `~unique_ptr<A>()` deletes `A`.

</details>

<details><summary>2. If <code>Test* t = new Test();</code> throws inside <code>Test::Test()</code>, does the memory allocated by <code>operator new</code> for <code>Test</code> itself leak?</summary>

No. The `new` expression automatically calls the matching `operator delete` to free the raw memory of `Test` if `Test::Test()` throws. Only *additional* raw allocations made manually inside `Test::Test()` (stored in raw pointer members) leak.

</details>

<details><summary>3. If no other exception is active and a C++17 destructor throws <code>std::runtime_error</code>, will an enclosing <code>catch (const std::runtime_error&amp;)</code> catch it?</summary>

No! Since C++11, destructors are implicitly `noexcept(true)`, so letting an exception escape a destructor immediately invokes `std::terminate()` even during normal scope exit.

</details>

---

## Interview questions

<details><summary>What happens when a constructor throws an exception?</summary>

Construction stops immediately; the class's own destructor does **not** execute because the object was never fully constructed. However, C++ automatically destroys every base subobject and data member that *did* finish constructing, in reverse order of construction. If the object was being created with `new`, C++ also frees the allocated raw memory via `operator delete`.

</details>

<details><summary>Why should destructors never throw exceptions in C++?</summary>

Two reasons: (1) A destructor may be called during stack unwinding caused by another exception; throwing a second exception simultaneously immediately calls `std::terminate()`. (2) Since C++11, destructors are implicitly `noexcept(true)`, so any escaping exception calls `std::terminate()` even outside stack unwinding. Destructors should handle errors internally, and classes with fallible cleanup should offer an explicit `close()`/`flush()` method.

</details>

<details><summary>How do you make a class constructor exception-safe when it must acquire multiple resources?</summary>

Follow the "one resource per RAII object" principle (Rule of Zero). Store each resource in its own RAII member (`std::unique_ptr`, `std::vector`, `std::fstream`, or a small dedicated handle class). If acquiring resource #2 fails and throws, C++ automatically runs the destructor of resource #1's RAII member during partial-construction rollback.

</details>

<details><summary>How does a delegating constructor affect destructor invocation if it throws?</summary>

If a delegating constructor delegates to a target constructor and the target constructor completes successfully, the object is already considered constructed. Therefore, if the body of the delegating constructor subsequently throws, the class's destructor **will** be invoked.

</details>

---

## Related
- [Stack Unwinding & RAII](02-Stack-Unwinding-and-RAII.md)
- [noexcept Specifier & Operator](05-noexcept-Specifier-and-Operator.md)
- [Constructors, Destructors & Initialization](../04-Classes-and-Objects/02-Constructors-Destructors-and-Initialization.md)
- [Rule of 5 & Rule of 0](../05-Move-Semantics/03-Rule-of-5-and-Rule-of-0.md)
- [std::unique_ptr](../07-Memory-Management-Part-II/01-unique_ptr.md)
