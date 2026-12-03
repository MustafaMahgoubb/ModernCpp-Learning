---
tags: [cpp, cpp/goodies, cpp/strings]
aliases: [std::string, C-style strings, Raw strings, strcpy, strcat, c_str, npos, String literal s suffix]
course: "08 - More C++ Goodies"
videos: "3. Strings – Part I (Raw Strings) · 4. Strings – Part II (std::string)"
---

# C-Style Strings vs `std::string`

> [!TIP]
> **TL;DR**: C-style strings are `char` arrays ending in `'\0'`: you manage the size, the memory, the `+1` for the terminator and the `delete[]` yourself, and returning one from a function is easy to get wrong. `std::string` (`<string>`) manages its own memory, grows as needed, knows its length in O(1), copies and returns by value safely, and has operators: `+`, `+=`, `==`, `<`, `[]`, `<<`, `>>`. Use `std::string` everywhere and call `.c_str()` when a C API needs a `const char*`.

**Contents**
1. The problem: combining names with C strings
2. Four bugs, one by one
3. `std::string`: the same task
4. The `std::string` toolbox
5. In memory

---

## Part 1: The problem: combining names with C strings

```cpp
const char* Combine(const char* pFirst, const char* pLast) {
    char fullname[20];
    strcpy(fullname, pFirst);
    strcat(fullname, pLast);
    return fullname;
}

int main() {
    char first[10];
    char last[10];
    std::cin.getline(first, 10);
    std::cin.getline(last, 10);
    const char* pFullName = Combine(first, last);
    std::cout << pFullName;        // prints garbage
}
```

(Visual Studio rejects `strcpy`/`strcat` as unsafe until you define `_CRT_SECURE_NO_WARNINGS`; that's a Microsoft check, see the note in [Dynamic Arrays](../03-Memory-Management-Part-I/02-Dynamic-Arrays-and-2D-Arrays.md).)

---

## Part 2: Four bugs, one by one

### Bug 1: returning a local array
```
warning: address of local variable 'fullname' returned [-Wreturn-local-addr]
```
`fullname` lives in `Combine`'s stack frame, which is gone after `return`. The pointer dangles, and the memory gets reused → garbage output.

### Bug 2: fixed sizes
Names longer than 9 characters don't fit in `first`/`last`, and the combination may not fit in 20.

### Fix attempt: allocate on the heap with the right size
```cpp
char* fullname = new char[strlen(pFirst) + strlen(pLast)];
strcpy(fullname, pFirst);
strcat(fullname, pLast);
return fullname;
```

### Bug 3: who frees it, and how?
The caller must remember `delete[] pFullName;`, and from a bare `char*` it can't tell whether it came from `new`, `new[]`, `malloc` or a string literal; it has to read `Combine`'s code.

### Bug 4: the missing byte
`strcpy`/`strcat` always write the `'\0'` terminator, even past the end of the buffer. Without `+ 1` that's a **buffer overflow**: the Debug build crashes at `delete[]` because the heap is corrupted. Correct size: `strlen(pFirst) + strlen(pLast) + 1`.

```
 "Umar" + "Lone" = 8 chars, but 9 bytes needed:
 ┌─┬─┬─┬─┬─┬─┬─┬─┬──┐
 │U│m│a│r│L│o│n│e│\0│ ← 9th byte: outside an 8-byte allocation
 └─┴─┴─┴─┴─┴─┴─┴─┴──┘
```

Every one of these is a detail you must remember, every time.

---

## Part 3: `std::string`: the same task

```cpp
#include <string>

std::string Combine(const std::string& first, const std::string& last) {
    return first + last;            // + concatenates; returned by value: safe and cheap (move/elision)
}

int main() {
    std::string first, last;        // empty strings
    std::getline(std::cin, first);  // whole line, any length
    std::getline(std::cin, last);
    std::string fullname = Combine(first, last);
    std::cout << fullname << '\n';
}                                   // memory freed automatically
```

No sizes, no `+1`, no `new`, no `delete`, no dangling pointers.

---

## Part 4: The `std::string` toolbox

| Task | Code | Notes |
|---|---|---|
| Create | `std::string s;` `std::string s{"Hello"};` `s = "Hello";` | |
| C++14 literal | `using namespace std::string_literals; auto s = "Hello"s;` | `"..."s` creates a `std::string`, not a `const char*` |
| Access a char | `s[0] = 'W';` `char c = s[1];` | `s.at(i)` checks bounds (throws) |
| Print / read a word | `std::cout << s;` `std::cin >> s;` | `>>` stops at whitespace |
| Read a line | `std::getline(std::cin, s);` | no size needed |
| Length | `s.length()` / `s.size()` | **O(1)**: stored, unlike `strlen` which scans to `'\0'` (O(n)) |
| Concatenate | `s = s1 + s2;` `s += "!";` | |
| Insert | `s.insert(6, "C++ ");` | `"Hello World"` → `"Hello C++ World"` (measured) |
| Compare | `s1 == s2`, `!=`, `<`, `>` | compares contents, not addresses |
| Remove | `s.erase(0, 5);` `s.erase();` `s.clear();` | `erase(0, 5)` on `"Hello C++ World"` → `" C++ World"` |
| Find | `auto pos = s.find("World", 0);` | position, or `std::string::npos` if absent |
| To C API | `printf("%s", s.c_str());` | null-terminated, valid while `s` is unchanged |

### `find` and `npos`

```cpp
std::string s = "Hello World";
auto pos = s.find("World");          // 6
if (s.find("xyz") != std::string::npos) { ... }   // npos means "not found"
```

> [!NOTE]
> The course says `npos` "has the value −1". It's `static_cast<std::size_t>(-1)`, the **largest `size_t`**: measured `18446744073709551615` on 64-bit. Always compare with `std::string::npos`, and store positions in `std::size_t`/`auto`, not `int`.

### Initialization styles
`std::string s = "Hi";`, `std::string s("Hi");`, `std::string s{"Hi"};` all produce the same string. The course prefers direct/brace initialization; `auto s = "Hi"s;` is the most concise.

---

## Part 5: In memory

`sizeof(std::string)` is **32** on 64-bit GCC (measured): a pointer to the characters, the size, and either the capacity or a small inline buffer.

```
 long string ("Hello C++ World, quite a long one")    short string ("Hi"): small string optimization
 ┌───────────────────────┐                             ┌───────────────────────┐
 │ ptr ──────────────────┼──► heap: "Hello C++..."\0   │ ptr ──► (points inside│
 │ size     = 33         │                             │ size     = 2          │    the object)
 │ capacity = 33         │                             │ buffer: "Hi\0"        │  no heap allocation
 └───────────────────────┘                             └───────────────────────┘
```

Strings up to 15 characters (libstdc++) are stored **inside the object** itself, with no heap allocation. Longer ones allocate, and grow by reallocating, like a [vector](07-std-vector-Basics.md).

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Returning a pointer to a local `char[]` | Return `std::string` by value |
| `new char[strlen(s)]` | `+ 1` (or just `std::string`) |
| `int pos = s.find(...)` and comparing with `-1` | `auto pos`, compare with `std::string::npos` |
| Keeping `s.c_str()` after modifying/destroying `s` | Call `c_str()` right where it's needed |
| `s[i]` out of range | `s.at(i)` when unsure |

## Summary

- C strings: manual size, `'\0'`, `+1`, `new[]`/`delete[]`, dangling returns. Error-prone.
- `std::string`: automatic memory, O(1) length, operators, safe return by value.
- `find` returns `npos` (max `size_t`) when not found.
- `c_str()` bridges to C APIs; `"..."s` (C++14) makes `std::string` literals.

---

## Check yourself

<details>
<summary>1. Why did the C version crash in Debug at <code>delete[]</code> and not at <code>strcat</code>?</summary>

`strcat` wrote the terminator one byte past the allocation, silently corrupting heap bookkeeping; the debug heap only checks its guard bytes when the block is freed.

</details>

<details>
<summary>2. Why is <code>s.length()</code> faster than <code>strlen(p)</code>?</summary>

`std::string` stores its size; `strlen` must scan every character until `'\0'`.

</details>

<details>
<summary>3. What does <code>auto s = "abc"s;</code> require?</summary>

C++14 and `using namespace std::string_literals;` (or `std::literals`) to make the `s` suffix visible.

</details>

## Interview questions

<details>
<summary>Why prefer <code>std::string</code> over C strings?</summary>

It manages memory automatically (RAII), knows its length in O(1), grows as needed, supports copy/move/compare/concatenate with natural operators, and can't overflow through its own operations. C strings require manual buffer sizing, null termination and freeing, causing overflows, leaks and dangling pointers.

</details>

<details>
<summary>What is the small string optimization (SSO)?</summary>

Implementations store short strings directly inside the `std::string` object (using space that otherwise holds the capacity/pointer), avoiding heap allocation. For libstdc++ the limit is 15 characters.

</details>

<details>
<summary>What does <code>std::string::npos</code> represent?</summary>

The maximum value of `size_t`, used by `find` and similar functions to mean "not found", and as "until the end" in functions taking a length.

</details>

---

## Related
- [String Streams](03-String-Streams.md)
- [User-Defined Literals](04-User-Defined-Literals.md)
- [std::vector Basics](07-std-vector-Basics.md)
- [Dynamic Arrays & strings](../03-Memory-Management-Part-I/02-Dynamic-Arrays-and-2D-Arrays.md)
