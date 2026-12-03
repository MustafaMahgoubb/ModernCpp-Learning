---
tags: [cpp, cpp/basics, cpp/functions]
aliases: [Functions, Function declaration, Function prototype, Function definition, Header files, Default arguments, Call stack]
course: "02 - Basic Language Facilities"
videos: "6. Functions Basics I · 7. Functions Basics II · 19. Default Function Arguments"
---

# Functions: Declaration, Definition, Headers & Default Arguments

> [!TIP]
> **TL;DR**: A function packages reusable statements under a name. The compiler must see a **declaration** (prototype) before any call; the **definition** (body) can be elsewhere. Convention: declarations in a **header** (`.h`), definitions in a **source file** (`.cpp`), and other files `#include` the header, never the `.cpp`. **Default arguments** let callers omit trailing arguments; they're written in the declaration, from the right.

**Contents**
1. Why functions
2. Syntax and terminology
3. What happens in memory during a call
4. Declaration vs definition
5. Organizing code: headers and source files
6. Default arguments

---

## Part 1: Why functions

Without functions, code used in several places gets **copy-pasted**. Every fix must then be repeated everywhere, and in a large program some copy gets missed.

A function:
- is written **once** and called any number of times, from anywhere,
- makes the program **modular**: small, cohesive pieces that work together,
- reduces complexity: callers only need to know *what* it does, not *how*.

---

## Part 2: Syntax and terminology

```cpp
 return-type   name   (parameter list)
     │          │       │
     int        Add   (int x, int y)        ← declaration part
     {                                      ┐
         int sum = x + y;                   │ body
         return sum;                        │
     }                                      ┘
```

```cpp
int  Add(int x, int y);     // takes two ints, returns an int
void Print(char ch);        // returns nothing → void, no return value needed
void Clear();               // no parameters (same as Clear(void))

int result = Add(3, 5);     // call: 3 and 5 are the ARGUMENTS for parameters x and y
Add(3, 5);                  // you may ignore a return value
```

- **Parameters**: the variables in the function's definition (`x`, `y`). They're local to the function; their names have nothing to do with the caller's variable names.
- **Arguments**: the values passed at the call. Every parameter without a default needs one.
- Only **one value** can be returned (return a struct, `std::pair` or `std::tuple` for several).
- `main` is special: the entry point, returns `int`, optionally takes `int argc, char* argv[]` for command-line arguments.

> [!NOTE]
> The course defines a function's *signature* as "return type + parameters". In C++ terms, the signature used to tell overloads apart is the **name + parameter types** (+ `const`/ref qualifiers for members); the return type isn't part of it. See [Function Overloading](10-Function-Overloading-and-Name-Mangling.md).

---

## Part 3: What happens in memory during a call

```cpp
int Add(int x, int y) { int sum = x + y; return sum; }

int main() {
    int a = 3, b = 5;
    int result = Add(a, b);
}
```

Each call gets a **stack frame** holding its parameters, local variables and the return address:

```
 Before the call               During Add(a, b)               After return
 ┌──────────────────┐          ┌──────────────────┐           ┌──────────────────┐
 │ main's frame     │          │ main's frame     │           │ main's frame     │
 │  a = 3           │          │  a = 3           │           │  a = 3           │
 │  b = 5           │          │  b = 5           │           │  b = 5           │
 │  result = ?      │          │  result = ?      │           │  result = 8      │
 └──────────────────┘          ├──────────────────┤           └──────────────────┘
                               │ Add's frame      │             Add's frame is gone
                               │  return address  │             (its memory is reused
                               │  x = 3  (copy)   │              by the next call)
                               │  y = 5  (copy)   │
                               │  sum = 8         │
                               └──────────────────┘
```

- Arguments are **copied** into the parameters (pass by value). Changing `x` doesn't change `a`. To change the caller's variable, pass a [pointer](05-Pointers.md) or [reference](06-References.md).
- When the function returns, its frame disappears. Never return a pointer or reference to a local variable.
- The work of setting up a frame, jumping and returning is the **call overhead** that [inline functions](11-Inline-Functions-vs-Macros.md) try to remove.

(On ARM64/x86-64 the first few arguments are actually passed in registers; the diagram shows the logical model.)

---

## Part 4: Declaration vs definition

```cpp
int main() {
    int r = Add(1, 2);     // ❌ error: 'Add' was not declared in this scope
}
int Add(int x, int y) { return x + y; }
```

The compiler reads **top to bottom**. When it meets `Add`, it must already know what `Add` is. Fix: **declare** it first.

```cpp
int Add(int x, int y);     // declaration (prototype): name + parameters + return type, no body

int main() {
    int r = Add(1, 2);     // ✅
}

int Add(int x, int y) {    // definition: the body
    return x + y;
}
```

| | Declaration | Definition |
|---|---|---|
| Contains | signature, `;` | signature + body |
| How many | as many as you like | exactly **one** in the whole program (One Definition Rule) |
| Needed by | the compiler, before any call | the linker |

Parameter names are optional in a declaration (`int Add(int, int);`) but help readability.

> [!NOTE]
> The course says C would accept the call without a prototype by assuming it returns `int`. That "implicit int" rule is from C89; it was removed in C99, and modern C compilers reject it too.

---

## Part 5: Organizing code: headers and source files

Writing prototypes by hand in every file that calls a function doesn't scale. The convention:

```
 math.h  (declarations)          math.cpp  (definitions)          main.cpp  (uses them)
┌──────────────────────┐        ┌──────────────────────────┐     ┌───────────────────────┐
│ #pragma once         │        │ #include "math.h"        │     │ #include "math.h"     │
│ int Add(int, int);   │        │ int Add(int x, int y) {  │     │ int main() {          │
│ int Sub(int, int);   │        │     return x + y;        │     │     Add(1, 2);        │
└──────────────────────┘        │ }                        │     │ }                     │
                                └──────────────────────────┘     └───────────────────────┘
          compiled separately: math.cpp → math.o, main.cpp → main.o → linked together
```

- Group related functions (one concept) in one `.h`/`.cpp` pair, like `<iostream>` groups I/O.
- `#pragma once` (or `#ifndef MATH_H / #define MATH_H / #endif` include guards) stops a header from being included twice in the same translation unit.

> [!WARNING]
> **Never `#include` a `.cpp` file.** Its definitions would be compiled into every file that includes it, and the linker fails with *multiple definition of `Add(int, int)`*.

Functions defined directly in a file (outside any class) are **global functions**: `main`, `Add`, `Print`. Functions inside classes are **member functions** (Section 04).

For short demos, the course (and these notes) define functions **above** `main` so no separate prototype is needed. In real code, also put **inline functions** and **templates** in headers.

---

## Part 6: Default arguments

### ① What it is
Give parameters a default value in the **declaration**; callers can then omit them.

```cpp
void CreateWindow(const char* title, int x = -1, int y = -1,
                  int width = -1, int height = -1);       // -1 = "choose automatically"

void CreateWindow(const char* title, int x, int y, int width, int height) {   // no defaults here
    std::cout << title << ": " << x << ", " << y << ", " << width << ", " << height << "\n";
}

CreateWindow("Notepad", 100, 200, 800, 600);   // all given
CreateWindow("Notepad");                        // x, y, width, height = -1
CreateWindow("Notepad", 100, 200);              // width, height = -1
```

### ② How it works
The compiler **fills in** the missing arguments at the call site. `CreateWindow("Notepad")` is compiled exactly as `CreateWindow("Notepad", -1, -1, -1, -1)`. No runtime cost.

### ③ Rules
1. Defaults go **from the right**: once a parameter has a default, all parameters after it must have one.
   ```cpp
   void f(int a = 1, int b);       // ❌ error
   void f(int a, int b = 2);       // ✅
   ```
2. Callers fill arguments **from the left**; you can't skip one in the middle: there's no way to give `width` while using the default `x`.
3. Specify the default **once**, in the declaration (the header). Repeating it in the definition is an error ("default argument given for parameter 2").

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Calling a function before it's declared | Declare it (include its header) first |
| `#include "math.cpp"` | Include the header |
| Header included twice → redefinition errors | `#pragma once` / include guards |
| Default argument repeated in the definition | Only in the declaration |
| Returning a pointer/reference to a local variable | Return by value |

## Summary

- Functions = reusable, named blocks; parameters are local copies of the arguments.
- A call creates a stack frame; it disappears on return.
- Declare before use; define exactly once. Headers hold declarations, `.cpp` files definitions.
- Default arguments: in the declaration, from the right; the compiler inserts them at the call.

---

## Check yourself

<details>
<summary>1. Inside <code>Add(int x, int y)</code> you set <code>x = 100</code>. Does the caller's variable change?</summary>

No. `x` is a copy in `Add`'s stack frame.

</details>

<details>
<summary>2. <code>void f(int a, int b = 2, int c = 3);</code> Which calls are valid: <code>f(1)</code>, <code>f(1, 5)</code>, <code>f()</code>, <code>f(1, , 7)</code>?</summary>

`f(1)` and `f(1, 5)` are valid. `f()` misses `a`; `f(1, , 7)` isn't valid syntax.

</details>

<details>
<summary>3. Why does including a <code>.cpp</code> file cause a linker error and not a compiler error?</summary>

Each `.cpp` that includes it compiles fine on its own, but each object file now contains a definition of the same function. Only the linker sees all object files together and finds the duplicate.

</details>

## Interview questions

<details>
<summary>What is the difference between a declaration and a definition?</summary>

A declaration introduces a name and its type (for a function: name, parameters, return type) so it can be used. A definition also provides the body (or, for a variable, allocates storage). A program can declare something many times but must define it exactly once (One Definition Rule), except inline functions/variables and templates, which may be defined in several translation units if all definitions are identical.

</details>

<details>
<summary>Why do we put declarations in header files?</summary>

Each `.cpp` is compiled separately and needs to know the declarations of the functions it calls. Headers let every file include the same declarations instead of rewriting them, keeping them consistent. Definitions stay in one `.cpp` so the linker finds exactly one.

</details>

<details>
<summary>What are include guards / <code>#pragma once</code> for?</summary>

To prevent the same header's contents from appearing twice in one translation unit (e.g. via two different includes), which would cause redefinition errors for types and inline functions.

</details>

<details>
<summary>How are default arguments implemented? Can a virtual function have them?</summary>

The compiler inserts the default values at the call site, based on the declaration it sees there. Virtual functions can have them, but the defaults come from the static type at compile time while the body is chosen at runtime, so overrides with different defaults behave surprisingly. Avoid that.

</details>

---

## Related
- [Pointers](05-Pointers.md)
- [References](06-References.md)
- [Function Overloading & Name Mangling](10-Function-Overloading-and-Name-Mangling.md)
- [Inline Functions vs Macros](11-Inline-Functions-vs-Macros.md)
