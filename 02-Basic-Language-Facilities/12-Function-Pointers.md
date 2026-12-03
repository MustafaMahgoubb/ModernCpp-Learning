---
tags: [cpp, cpp/basics, cpp/functions]
aliases: [Function pointers, Callbacks, Pointer to function, atexit]
course: "02 - Basic Language Facilities"
videos: "21. Function Pointers"
---

# Function Pointers

> [!TIP]
> **TL;DR**: A function pointer holds the **address of a function**, so code can call a function chosen at runtime without knowing its name. Its type is the function's signature: `void (*pfn)(int, char) = Print;`. Call it as `pfn(8, '#')` or `(*pfn)(8, '#')`. Main use: **callbacks**: library code (sorting, `atexit`, drivers, event systems) calls *your* function. Use a `using` alias to keep the syntax readable.

**Contents**
1. What it is, in memory
2. Syntax
3. Calling through the pointer
4. Callbacks: the real purpose
5. Making it readable

---

## Part 1: What it is, in memory

Functions are machine code stored in memory (the `.text` section), so each function has an address. A function pointer stores that address:

```
  stack / data                      code (.text)
 ┌──────────────────────┐         ┌──────────────────────────┐
 │ pfn = 0x401136  ─────┼───────► │ 0x401136: Print(int,char)│
 └──────────────────────┘         │   push rbp ...           │
                                  └──────────────────────────┘
```

Calling through `pfn` = jumping to the address it holds. The caller doesn't need the function's name, only its address and signature.

---

## Part 2: Syntax

```cpp
void Print(int count, char ch) {
    for (int i = 0; i < count; ++i) std::cout << ch;
    std::cout << "\n";
}

void (*pfn)(int, char) = &Print;   // & is optional: a function's name converts to its address
void (*pfn2)(int, char) = Print;   // same thing
```

Reading the declaration:

```
 void   (*pfn)   (int, char)
  │       │          │
  │       │          └── parameter types of the function
  │       └───────────── pfn is a pointer  (parentheses are REQUIRED)
  └───────────────────── return type of the function
```

Without the parentheses, `void *pfn(int, char);` declares a **function** named `pfn` returning `void*`.

The pointer type must match the signature exactly:

```cpp
int (*pAdd)(int, int) = Add;      // ✅ if Add is int Add(int, int)
int (*pBad)(int)      = Add;      // ❌ error: invalid conversion
```

---

## Part 3: Calling through the pointer

```cpp
(*pfn)(8, '@');    // explicit dereference
pfn(5, '#');       // same, like a normal call
```

Output:

```
@@@@@@@@
#####
```

Like any pointer, check for `nullptr` before calling if it might be empty.

---

## Part 4: Callbacks: the real purpose

A **callback** is a function you hand to other code so it can call you back later. The other code is written once and customized through the pointer.

### `atexit`: run code when the program ends

```cpp
#include <cstdlib>

void EndMessage() { std::cout << "End of program\n"; }

int main() {
    atexit(EndMessage);          // registers the function pointer in the C library
    std::cout << "End of main\n";
}
```

```
End of main
End of program        ← called by the runtime after main returns
```

It doesn't matter where in `main` you call `atexit`; registration just stores the pointer.

### Customizing an algorithm

```cpp
bool Ascending(int a, int b)  { return a < b; }
bool Descending(int a, int b) { return a > b; }

void Sort(int* arr, int size, bool (*compare)(int, int)) {
    for (int i = 0; i < size - 1; ++i)
        for (int j = 0; j < size - 1 - i; ++j)
            if (!compare(arr[j], arr[j + 1]))      // the caller decides the order
                std::swap(arr[j], arr[j + 1]);
}

Sort(arr, 5, Ascending);
Sort(arr, 5, Descending);
```

`Sort` is written once; the comparison is plugged in. `std::sort`, C's `qsort` and most event/driver APIs work this way.

<details>
<summary><b>Real scenarios (embedded)</b></summary>

- **Interrupt vector table:** an array of function pointers at a fixed address; the CPU jumps to entry N when interrupt N fires.
- **Driver callbacks:** `HAL_UART_RegisterCallback(huart, RX_COMPLETE, MyRxHandler);`: the HAL calls your function when a transfer finishes.
- **Table-driven state machines:**
  ```cpp
  using StateHandler = void (*)();
  StateHandler handlers[] = { IdleState, RunningState, ErrorState };
  handlers[currentState]();     // dispatch without a switch
  ```
- C structs of function pointers (`struct file_operations` in the Linux kernel) are hand-made vtables: see [vtable & vptr](../09-Object-Oriented-Programming/05-Virtual-Mechanism-vtable-and-vptr.md).

</details>

---

## Part 5: Making it readable

```cpp
using PrintFn = void (*)(int, char);     // C++11 alias
typedef void (*PrintFnOld)(int, char);   // C style, same meaning

PrintFn pfn = Print;
void Register(PrintFn callback);
```

Compare: `void Register(void (*callback)(int, char));`. Returning a function pointer without an alias is famously unreadable: `void (*GetHandler(int id))(int, char);`.

> [!TIP]
> Modern alternatives: **lambdas** and `std::function` (Section 13) can also carry state (captured variables), which a plain function pointer can't. A **captureless** lambda converts to a function pointer, so it can be passed to C APIs like `atexit`.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `void *pfn(int);` declares a function | `void (*pfn)(int);` |
| Calling a null function pointer → crash | Check `if (pfn)` |
| Signature mismatch forced with a cast | Calling through a wrong type is undefined behavior; fix the signature |
| Hard-to-read nested declarations | `using` aliases |

## Summary

- Functions have addresses; a function pointer stores one.
- Type = the signature: `Ret (*name)(Params)`.
- Call with `p(args)` or `(*p)(args)`.
- Used for callbacks: `atexit`, sorting comparators, drivers, state machines.

---

## Check yourself

<details>
<summary>1. Declare a pointer <code>p</code> to <code>double Average(const int*, int)</code>.</summary>

`double (*p)(const int*, int) = Average;` or `using AvgFn = double (*)(const int*, int); AvgFn p = Average;`

</details>

<details>
<summary>2. Can a function pointer point to an inline function? Will the call through it be inlined?</summary>

Yes, an inline function has an address. A call through the pointer usually isn't inlined because the target is only known at runtime (unless the optimizer can prove it).

</details>

<details>
<summary>3. What's the difference between a callback and a regular call?</summary>

In a regular call, your code chooses and calls the function. With a callback, you give a function to another component, and *that* component decides when to call it.

</details>

## Interview questions

<details>
<summary>What is a function pointer and where is it used?</summary>

A pointer storing a function's address, typed by the function's signature. Used for callbacks (event handlers, comparison functions, `atexit`, thread entry points), dispatch tables (state machines, interrupt vectors) and plugin interfaces in C.

</details>

<details>
<summary>Function pointer vs <code>std::function</code> vs lambda?</summary>

A function pointer is just an address: cheap, C-compatible, but can't hold state. A lambda is an object with a unique type that can capture state; captureless lambdas convert to function pointers. `std::function` is a type-erased wrapper that can hold any callable with a matching signature (function pointer, lambda, functor) at the cost of possible heap allocation and an indirect call.

</details>

<details>
<summary>How are virtual functions related to function pointers?</summary>

They're implemented with function pointers: each class's vtable is an array of function pointers, and a virtual call loads one from the table and calls it indirectly.

</details>

---

## Related
- [Functions Basics](04-Functions-Basics.md)
- [Inline Functions vs Macros](11-Inline-Functions-vs-Macros.md)
- [The Virtual Mechanism: vtable & vptr](../09-Object-Oriented-Programming/05-Virtual-Mechanism-vtable-and-vptr.md)
