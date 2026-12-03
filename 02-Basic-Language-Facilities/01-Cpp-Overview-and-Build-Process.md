---
tags: [cpp, cpp/basics]
aliases: [C++ overview, First C++ program, Compilation process, Build process, Preprocessor, Linker, Debugging basics]
course: "02 - Basic Language Facilities"
videos: "1. What is C++ · 2. First C++ Program · 3. The C++ Compilation Process · 8. Overview of Debugging"
---

# C++ Overview, First Program & Build Process

> [!TIP]
> **TL;DR**: C++ is a general-purpose, low-level-capable language supporting procedural, object-oriented and generic programming, standardized by ISO (C++98 → 11 → 14 → 17 → 20 → 23). A program starts at `main()`. Building it takes three stages: the **preprocessor** expands `#include`/`#define`, the **compiler** turns each `.cpp` into an object file, and the **linker** joins object files and libraries into an executable. Syntax errors come from the compiler; "undefined reference" errors come from the linker.

**Contents**
1. What C++ is and why it's used
2. Anatomy of the first program
3. The build process, stage by stage
4. Debugging basics

---

## Part 1: What C++ is

- Created by **Bjarne Stroustrup** as "C with classes".
- **Multi-paradigm:**
  - *imperative/procedural*: C-style functions and structs,
  - *object-oriented*: classes, inheritance, polymorphism,
  - *generic*: templates that work with any type at full speed.
- **Close to the hardware like C**, with more features: references, exceptions, overloading, operator overloading, templates.
- **No runtime or virtual machine** needed (unlike Java, C#, Python): small memory footprint, predictable performance. That's why it's used for games and engines, finance, browsers, embedded and automotive software.
- **Portable:** compilers exist for almost every platform, so the same code can run on Linux, Windows, Android, iOS, QNX and bare-metal MCUs.

### Standards

| Standard | Highlights |
|---|---|
| C++98 / C++03 | first standard / bug-fix revision |
| **C++11** | the "modern C++" revolution: `auto`, range-for, lambdas, move semantics, smart pointers, `nullptr`, threads, uniform initialization |
| C++14 | refinements: generic lambdas, `make_unique` |
| C++17 | structured bindings, `if constexpr`, `std::optional`, `std::filesystem` |
| C++20 | concepts, ranges, coroutines, modules |
| C++23 | `std::expected`, `std::print`, more ranges |

> [!NOTE]
> The course stops at C++17. C++20 and C++23 have been published since; this repo mentions newer features where they change the advice.

**Modern C++** usually means C++11 and later: prefer smart pointers over raw `new`/`delete`, `auto`, range-for, move semantics, lambdas.

---

## Part 2: Anatomy of the first program

```cpp
// single-line comment
/* multi-line
   comment */

#include <iostream>          // standard headers have no .h

int main() {                 // entry point, called by the runtime
    std::cout << "Hello, C++" << std::endl;
    return 0;                // exit code → operating system (0 = success)
}
```

| Piece | Meaning |
|---|---|
| `#include <iostream>` | brings in the declarations for console I/O |
| `int main()` | first function your code runs; must return `int` in C++ |
| `std::cout` | object representing the console output, in namespace `std` |
| `<<` | **insertion operator**: inserts a value into the stream. Chain them: `cout << a << b` ("cascading") |
| `std::endl` | **manipulator**: inserts a newline **and flushes** the buffer |
| `return 0;` | exit status (`main` may omit it: reaching the end means `return 0`) |

Two ways to use names from `std`:

```cpp
using namespace std;          // open the whole namespace
cout << "Hi";

std::cout << "Hi";            // fully qualified name (preferred in headers and larger code)
```

More in [Namespaces](13-Namespaces.md).

> [!TIP]
> `'\n'` vs `std::endl`: both end the line, but `endl` also flushes, which is slow inside loops. Use `'\n'` normally and `endl` (or `std::flush`) when output must appear immediately.

---

## Part 3: The build process

```
 main.cpp ─┐                                                  ┌─► libstdc++, libc
 math.cpp ─┤                                                  │
           ▼                                                  │
  ┌──────────────┐   main.i   ┌──────────┐  main.o  ┌────────┐ ▼
  │ Preprocessor │ ─────────► │ Compiler │ ───────► │ Linker │ ───► program (executable)
  └──────────────┘            └──────────┘ math.o ─►└────────┘
   #include, #define          syntax check,          resolves calls
   #if... expanded            machine code           between files
   (text substitution)        per .cpp file          and libraries
```

| Stage | Input → Output | What it does | Typical errors |
|---|---|---|---|
| **Preprocessing** | `.cpp` → translation unit | replaces `#include` with the file's contents, expands macros, handles `#if` | missing header file |
| **Compilation** | translation unit → object file (`.o` / `.obj`) | checks syntax and types, generates machine code. **Each `.cpp` is compiled separately.** | syntax errors, type errors, "not declared in this scope" |
| **Linking** | object files + libraries → executable | connects each function call to the function's definition in some object file | "undefined reference", "multiple definition" |

Run each stage by hand with GCC:

```bash
g++ -E main.cpp -o main.i      # preprocess only: look at main.i to see the expanded code
g++ -c main.cpp -o main.o      # preprocess + compile (no linking)
g++ -c math.cpp -o math.o
g++ main.o math.o -o program   # link
./program
```

> [!NOTE]
> The compiler actually goes source → **assembly** → object code (`g++ -S` stops after generating assembly). The course groups these into one "compilation" step.

<details>
<summary><b>Extra: reading error messages</b></summary>

- **One mistake often produces several errors** (a missing quote can cause "missing terminating character" and then "expected ';'"). Fix the **first** error, rebuild.
- **Compiler error** → has a file and line number. Something is wrong in that `.cpp`.
- **Linker error** → mentions a function name, often mangled (`_Z3Addii`), with no line. A function is declared but never defined, its `.cpp` wasn't linked, or it's defined twice (for example, because a `.cpp` was `#include`d).

</details>

---

## Part 4: Debugging basics

The course uses Visual Studio. The ideas are the same in any debugger:

| Action | Visual Studio | gdb | VS Code |
|---|---|---|---|
| Start debugging | F5 | `run` | F5 |
| Run without debugger | Ctrl+F5 | — | Ctrl+F5 |
| Set breakpoint | click margin / F9 | `break file.cpp:12` | F9 |
| Step over (don't enter calls) | F10 | `next` | F10 |
| Step into a call | F11 | `step` | F11 |
| Step out (finish current function) | Shift+F11 | `finish` | Shift+F11 |
| Continue to next breakpoint | F5 | `continue` | F5 |
| Watch a variable | Watch window | `display x` / `print x` | Watch panel |
| Stop | Shift+F5 | `kill` / `quit` | Shift+F5 |

Compile with debug info and no optimization for a usable debugger: `g++ -g -O0`.

**Course example:** a factorial loop printed 24 instead of 120. Watching `i` and `result` step by step showed the loop stopped when `i` became 5: the condition was `i < 5` instead of `i <= 5`. Watching variables while stepping is the fastest way to find such off-by-one bugs.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `void main()` | Standard C++ requires `int main()` |
| `endl` in tight loops → slow output | Use `'\n'` |
| `#include "math.cpp"` → multiple definition at link time | Include headers only ([Functions](04-Functions-Basics.md)) |
| Fixing the 10th error first | Fix the first error, rebuild |

## Summary

- C++: multi-paradigm, no runtime, portable, ISO-standardized; modern = C++11+.
- Program starts at `int main()`. `std::cout << x` prints; `endl` = newline + flush.
- Build = **preprocess** (text) → **compile** (per `.cpp`, to object code) → **link** (resolve calls across files).
- Compiler errors have line numbers; linker errors are about missing or duplicate definitions.

---

## Check yourself

<details>
<summary>1. A function is declared in a header and called, but its <code>.cpp</code> isn't part of the build. Which stage fails, and with what kind of message?</summary>

The linker: "undefined reference to `Add(int, int)`". The compiler was satisfied by the declaration.

</details>

<details>
<summary>2. What does the preprocessor do with <code>#include &lt;iostream&gt;</code>?</summary>

It replaces the line with the full text of the header (and everything it includes) before compilation.

</details>

<details>
<summary>3. What's the difference between <code>std::endl</code> and <code>'\n'</code>?</summary>

Both end the line; `endl` also flushes the output buffer.

</details>

## Interview questions

<details>
<summary>Describe the stages of building a C++ program.</summary>

Preprocessing (include files, expand macros, conditional compilation) produces a translation unit per `.cpp`. Compilation checks it and generates assembly/object code for that unit only. Linking combines all object files and libraries, resolving references between them into an executable (or library). Each `.cpp` is compiled independently, which is why declarations (headers) are needed.

</details>

<details>
<summary>What is a translation unit?</summary>

A source file after preprocessing: the `.cpp` with all its `#include`s expanded and macros processed. The compiler works on one translation unit at a time.

</details>

<details>
<summary>Why doesn't C++ need a runtime like Java?</summary>

It compiles directly to native machine code for the target CPU and OS. There's no virtual machine or garbage collector; only small support libraries (the C/C++ standard libraries) are linked in.

</details>

<details>
<summary>What does <code>main</code>'s return value mean?</summary>

It's the program's exit status, passed to the operating system or parent process. 0 (or `EXIT_SUCCESS`) means success. Reaching the end of `main` without `return` returns 0.

</details>

---

## Related
- [Functions Basics](04-Functions-Basics.md)
- [Namespaces](13-Namespaces.md)
- [Primitive Types, Variables & Basic I/O](02-Primitive-Types-Variables-and-IO.md)
