---
tags: [cpp, cpp/basics]
aliases: [Primitive types, Fundamental types, Variables, Type sizes, cin, cout, getline, Basic I/O]
course: "02 - Basic Language Facilities"
videos: "4. Primitive Types & Variables · 5. Basic Input/Output"
---

# Primitive Types, Variables & Basic I/O

> [!TIP]
> **TL;DR**: C++ has **arithmetic types** (integral: `bool`, `char`, `short`, `int`, `long`, `long long`; floating point: `float`, `double`, `long double`) and `void`. Their **sizes depend on the platform**: only minimums are guaranteed; use `<cstdint>` (`int32_t`, `uint8_t`) when the size matters. Always initialize variables: reading an uninitialized local is undefined behavior. `std::cout << x` prints, `std::cin >> x` reads one whitespace-separated value, `getline` reads a whole line.

**Contents**
1. The type system
2. Sizes and ranges
3. Declaring and initializing variables
4. Output with `cout`
5. Input with `cin` and `getline`

---

## Part 1: The type system

```
 Fundamental types
 ├── void                      "no type": function returns nothing, void* = pointer to anything
 └── Arithmetic types
     ├── Integral
     │   ├── bool              true / false
     │   ├── char, wchar_t, char16_t, char32_t (char8_t in C++20)
     │   └── short, int, long, long long
     └── Floating point
         └── float, double, long double
```

**Modifiers** change size or sign:
- `signed` / `unsigned`: **integral types only** (no `unsigned float`)
- `short` / `long`: `short int`, `long int`, `long long int`, `long double`

**Qualifiers** like `const`, `volatile` (and the storage class `static`) can apply to any type. See [const](07-const-Qualifier.md).

---

## Part 2: Sizes and ranges

The standard only guarantees **minimum** sizes and `1 == sizeof(char) <= sizeof(short) <= sizeof(int) <= sizeof(long) <= sizeof(long long)`. Real sizes depend on the platform:

| Type | Course (Windows) | Linux x86-64 / ARM64 (measured, GCC) | Guaranteed minimum |
|---|---|---|---|
| `bool` | 1 | 1 | — |
| `char` | 1 | 1 | 8 bits |
| `wchar_t` | **2** | **4** | — |
| `short` | 2 | 2 | 16 bits |
| `int` | 4 | 4 | 16 bits |
| `long` | **4** | **8** | 32 bits |
| `long long` | 8 | 8 | 64 bits |
| `float` | 4 | 4 | — |
| `double` | 8 | 8 | — |
| `long double` | **8** | **16** | — |

> [!WARNING]
> `long` is 4 bytes on Windows but 8 on 64-bit Linux, and `int` can be 16 bits on small microcontrollers. Code that assumes sizes breaks when ported. When the size matters (registers, file formats, network packets, CAN frames), use **fixed-width types** from `<cstdint>`: `int8_t`, `uint16_t`, `int32_t`, `uint64_t`...

**Ranges** (minimum/maximum value) come from headers, so you don't memorize them:

```cpp
#include <climits>     // INT_MIN, INT_MAX, CHAR_BIT, LLONG_MAX ...
#include <cfloat>      // FLT_MAX, DBL_EPSILON ...
#include <limits>      // the C++ way

std::cout << INT_MIN << " " << INT_MAX << "\n";              // -2147483648 2147483647
std::cout << std::numeric_limits<int>::max() << "\n";       // 2147483647
std::cout << std::numeric_limits<float>::max() << "\n";     // 3.40282e+38
```

---

## Part 3: Declaring and initializing variables

```cpp
int i;               // declared, NOT initialized → garbage value
int a, b, c;         // several of the same type
int x = 0;           // initialized; 0 is the "initializer"
char ch = 'a';
bool flag = false;   // true / false (0 → false, any non-zero → true)
float f = 8.2f;      // f suffix: a float literal (8.2 alone is a double)
double d = 8.2;
int arr[5];                  // uninitialized array
int arr2[5] = {1, 2, 3};     // initialized: remaining elements become 0
```

### Uninitialized variables

```cpp
int i;
std::cout << i;      // ❌ undefined behavior: whatever bytes were on the stack
```

```
 stack frame of main
┌──────────────┐
│ i = 0x7F3A?? │ ← leftover bytes from earlier function calls
└──────────────┘
```

> [!NOTE]
> In the course, Visual Studio **refuses** to build this ("uninitialized local variable 'i' used") because of its SDL checks. GCC/Clang only **warn** (`-Wall` → `-Wuninitialized`/`-Wmaybe-uninitialized`) and the program runs with a garbage value. Global and `static` variables are different: they're zero-initialized automatically.

**Rule:** always initialize. C++11 [uniform initialization](03-Uniform-Initialization.md) (`int i{};` → 0) makes it easy.

---

## Part 4: Output with `cout`

`std::cout` is an object of `std::ostream` (a typedef of `basic_ostream<char>`), declared in `<iostream>`. It represents the console.

```cpp
std::cout << "Hello world" << 10 << ' ' << 8.2f << std::endl;
```

```
 "Hello world" ──► cout
              10 ──► cout        evaluated left to right:
                 ' ' ──► cout    each << returns cout itself,
                    8.2 ──► cout so the next << continues on it
                       endl ──► newline + flush
```

Escape sequences inside strings: `\n` newline, `\t` tab, `\\` backslash, `\"` quote.

---

## Part 5: Input with `cin` and `getline`

`std::cin` is an object of `std::istream`, representing the keyboard. The **extraction operator** `>>` reads a value into a variable:

```cpp
int age;
std::cout << "What is your age? ";
std::cin >> age;
std::cout << "Your age is " << age << "\n";
```

### `>>` stops at whitespace

```cpp
char name[64];
std::cin >> name;            // input: "Umar Lone"  → name = "Umar"
```

`>>` skips leading whitespace and stops at the next space, tab or newline. The rest (`" Lone\n"`) stays in the input buffer for the next read.

### Reading a whole line

```cpp
char buffer[64];
std::cin.getline(buffer, 64, '\n');   // up to 63 chars, stop at Enter ('\n' is the default)

std::string line;                     // modern way: no fixed size
std::getline(std::cin, line);
```

> [!NOTE]
> The subtitles say the delimiter is `' '`; for reading a full name with spaces it must be `'\n'` (the default), so you can just write `cin.getline(buffer, 64)`.

<details>
<summary><b>Extra: mixing <code>>></code> and <code>getline</code> (classic bug)</b></summary>

```cpp
int age;
std::string name;
std::cin >> age;               // input "25⏎" → reads 25, leaves '\n' in the buffer
std::getline(std::cin, name);  // reads up to that leftover '\n' → name is EMPTY
```

Fix: skip the leftover newline first:

```cpp
std::cin >> age;
std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
std::getline(std::cin, name);
// or: std::getline(std::cin >> std::ws, name);
```

</details>

<details>
<summary><b>Real scenario: fixed-width types in embedded code</b></summary>

```cpp
#include <cstdint>

struct CanFrame {
    uint32_t id;          // exactly 32 bits on every platform
    uint8_t  dlc;         // data length code: 0..8
    uint8_t  data[8];
};

volatile uint32_t* const GPIO_DATA = reinterpret_cast<volatile uint32_t*>(0x40020014);
```

A register or protocol field has a fixed bit width. `int` or `long` could be 16, 32 or 64 bits depending on the target; `uint32_t` is always 32.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Assuming `long` is 4 (or 8) bytes | Use `<cstdint>` fixed-width types |
| Reading an uninitialized local | Always initialize (`int i{};`) |
| `float f = 8.2;` silently converts a double | Write `8.2f` |
| `cin >> name` reads only the first word | `std::getline` |
| `getline` after `>>` returns an empty line | `cin.ignore(...)` or `std::ws` first |

## Summary

- Fundamental types: `void` + arithmetic (integral, floating point). `signed`/`unsigned` only on integrals.
- Sizes are platform-dependent; ranges in `<climits>`, `<cfloat>`, `std::numeric_limits`.
- Uninitialized local variables hold garbage: always initialize.
- `cout <<` writes, `cin >>` reads one token, `getline` reads a line.

---

## Check yourself

<details>
<summary>1. What's <code>sizeof(long)</code> on 64-bit Linux and on 64-bit Windows?</summary>

8 on Linux (LP64 model), 4 on Windows (LLP64 model).

</details>

<details>
<summary>2. The user types <code>42 hello</code>. After <code>cin >> n;</code>, what's left in the input buffer?</summary>

`" hello\n"`. `>>` stopped at the space after `42`.

</details>

<details>
<summary>3. Is <code>unsigned double</code> valid?</summary>

No. `signed`/`unsigned` apply only to integral types.

</details>

## Interview questions

<details>
<summary>What does the C++ standard guarantee about the size of <code>int</code>?</summary>

At least 16 bits, and `sizeof(short) <= sizeof(int) <= sizeof(long)`. On today's desktop and phone platforms it's 32 bits, but that's a platform choice. Use `int32_t` when you need exactly 32 bits.

</details>

<details>
<summary>What value does an uninitialized variable have?</summary>

Local (automatic) variables: indeterminate; reading them is undefined behavior. Global, namespace-scope and `static` variables: zero-initialized. Class types run their default constructor.

</details>

<details>
<summary>Why is <code>volatile</code> used in embedded code?</summary>

It tells the compiler the value can change outside the program's control (hardware registers, memory shared with an ISR or DMA), so every read and write must actually happen and can't be optimized away or cached in a register. It doesn't make access atomic or thread-safe.

</details>

<details>
<summary>What's the difference between <code>cin >> s</code> and <code>getline(cin, s)</code>?</summary>

`>>` skips leading whitespace and reads one whitespace-delimited token, leaving the delimiter in the buffer. `getline` reads everything up to the newline (consuming and discarding it), including spaces.

</details>

---

## Related
- [Uniform Initialization](03-Uniform-Initialization.md)
- [The const Qualifier](07-const-Qualifier.md)
- [C++ Overview & Build Process](01-Cpp-Overview-and-Build-Process.md)
