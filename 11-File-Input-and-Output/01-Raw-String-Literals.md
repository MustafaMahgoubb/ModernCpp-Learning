---
tags: [cpp, cpp/file-io, cpp/cpp11, cpp/strings]
aliases: [Raw string literals, R"()", Custom delimiter raw string]
course: "11 - File Input & Output"
videos: "1. Raw String Literals (C++11)"
---

# Raw String Literals (C++11)

> [!TIP]
> **TL;DR**: A **raw string literal** (`R"(...)"`) tells the compiler to treat every character inside the parentheses literally — backslashes (`\`), quotes (`"`), and newlines are **not** interpreted as escape sequences. When the string itself needs to contain `)"`, supply a custom delimiter up to 16 characters (`R"MSG(...)MSG"`). Essential for Windows file paths, regular expressions, JSON/XML/HTML snippets, and multi-line SQL or shaders.

| Form | Example | Stored characters |
|---|---|---|
| Regular literal | `"C:\\temp\\newfile.txt"` | `C:\temp\newfile.txt` |
| Raw literal | `R"(C:\temp\newfile.txt)"` | `C:\temp\newfile.txt` |
| Custom delimiter | `R"MSG(C++11 "(raw)" string)MSG"` | `C++11 "(raw)" string` |

**Contents**
1. The problem: backslash escape sequences corrupt paths and patterns
2. Basic raw string literals `R"(...)"`
3. Custom delimiters when `)"` appears inside the text
4. Multi-line raw strings and encoding prefixes

---

## Part 1: The problem — accidental escape sequences

In a normal C++ string literal, `\` starts an escape sequence (`\t` = tab, `\n` = newline, `\"` = quote). Writing a Windows path directly silently corrupts the filename:

```cpp
#include <iostream>
#include <string>

int main() {
    std::string filename{ "C:\temp\newfile.txt" }; // ❌ \t = tab, \n = newline!
    std::cout << filename << '\n';
}
```

Output:
```text
C:      emp
ewfile.txt
```

To fix it with classic string literals, you must double every backslash (`"C:\\temp\\newfile.txt"`). For Windows paths, regexes like `"^\\d{4}-\\d{2}-\\d{2}$"`, or embedded JSON/XML/HTML with lots of `\"` and `\\`, double-escaping quickly becomes unreadable and error-prone ("leaning toothpick syndrome").

---

## Part 2: Basic raw string literals `R"(...)"`

### What it is
Introduced in C++11, a raw string literal prefixes the opening quote with `R` and wraps the literal body inside `(` and `)`:

```
  R"delimiter( raw characters... )delimiter"
  ▲           ▲                  ▲
  │           │                  └── closing delimiter + quote
  │           └── opening paren (not part of the string)
  └── raw prefix (uppercase R only)
```

### Example

```cpp
#include <iostream>
#include <string>

int main() {
    std::string filename{ R"(C:\temp\newfile.txt)" };
    std::cout << filename << '\n'; // prints: C:\temp\newfile.txt
}
```

### How it works in memory
At runtime, a raw string literal produces the **exact same** null-terminated `const char[N]` array in read-only static storage (`.rdata` / `.rodata`) as a regular string literal — there is **zero runtime overhead**. The `R"( ... )"` syntax is purely a **lexer/compile-time** rule that disables escape-sequence processing.

```
  Source: R"(C:\temp\newfile.txt)"
               │ (compile-time lexing: no \t or \n translation)
               ▼
  .rdata:  ['C'][':']['\']['t']['e']['m']['p']['\']['n']['e']['w']['f']['i']['l']['e']['.']['t']['x']['t']['\0']
           (20 bytes, identical to "C:\\temp\\newfile.txt")
```

---

## Part 3: Custom delimiters when `)"` appears inside the text

What if the text itself contains the two-character sequence `)"`?

```cpp
// ❌ COMPILE ERROR: compiler ends the raw string at the first )"
std::string bad{ R"(C++ introduced filesystem API "(In C++17)")" };
```

The compiler sees `)"` after `In C++17` and terminates the literal early, leaving trailing junk.

### The fix: custom delimiter (`d-char-sequence`)

Place a matching delimiter token between `"` and `(` at the start, and between `)` and `"` at the end:

```cpp
#include <iostream>
#include <string>

int main() {
    std::string message{ R"MSG(C++ introduced filesystem API "(In C++17)")MSG" };
    std::cout << message << '\n';
}
```

Output:
```text
C++ introduced filesystem API "(In C++17)"
```

### Delimiter rules
- **Maximum length:** 16 characters.
- **Forbidden characters:** whitespace (space, tab, newline), backslash `\`, parentheses `(` and `)`.
- Must match **character-for-character** on both ends (`R"===( ... )==="` is a common convention).

---

## Part 4: Multi-line raw strings and encoding prefixes

Raw string literals can span multiple lines directly — every actual newline and leading indentation space becomes part of the string:

```cpp
const char* json = R"JSON({
  "device": "ECU_01",
  "path": "C:\logs\can0.bin"
})JSON";
```

Raw literals also combine with Unicode/wide encoding prefixes (`R` always comes **last** before `"`):

| Prefix | Element type |
|---|---|
| `R"(...)"` | `const char[]` |
| `u8R"(...)"` | `const char[]` (C++11/17) / `const char8_t[]` (C++20) |
| `uR"(...)"` | `const char16_t[]` |
| `UR"(...)"` | `const char32_t[]` |
| `LR"(...)"` | `const wchar_t[]` |

<details><summary><b>Real scenario: AT commands, regexes, and linker/JSON configs in embedded tools</b></summary>

When writing a C++ diagnostic tool that parses NMEA GPS sentences or UDS/JSON configuration files, regexes like `R"(^\$GPGGA,(\d+\.\d+),(\d+\.\d+),([NS]),)"` stay readable and copy-pasteable directly into regex testers without doubling every `\d` and `\$`.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Writing `r"(...)"` with lowercase `r` | Prefix must be uppercase **`R`** |
| Including `)"` inside `R"(...)"` without a custom delimiter | Add a custom delimiter such as `R"MSG(...)MSG"` or `R"===(...)==="` |
| Putting spaces, `(`, `)`, or `\` in the delimiter, or exceeding 16 characters | Keep delimiters short (`MSG`, `JSON`, `===`), ≤ 16 chars, no whitespace/parens/backslashes |
| Indenting multi-line raw strings to match surrounding C++ code | Remember every leading space inside `R"(...)"` is **included in the string** |
| Writing `Ru8"(...)"` | Encoding prefix always precedes `R`: `u8R"(...)"`, `LR"(...)"` |

---

## Summary

- `R"(...)"` disables all escape-sequence parsing (`\n`, `\t`, `\\`, `\"`) at compile time with zero runtime cost.
- Use a custom delimiter (`R"DELIM(...)DELIM"`, ≤ 16 chars) whenever the content contains `)"`.
- Raw string literals preserve literal newlines and combine with `u8`, `u`, `U`, and `L` prefixes (`u8R"(...)"`, `LR"(...)"`).

---

## Check yourself

<details><summary>1. What is the length (<code>std::strlen</code>) of <code>R"(\n\t)"</code>?</summary>

**4** — the literal stores the four characters `'\\'`, `'n'`, `'\\'`, `'t'` (plus the null terminator), NOT a newline and a tab.

</details>

<details><summary>2. Why does <code>R"my delim(hello)my delim"</code> fail to compile?</summary>

Raw string delimiters cannot contain **whitespace** (nor `\`, `(`, `)`), and must be at most 16 characters long. Use `R"my_delim(hello)my_delim"`.

</details>

<details><summary>3. Does <code>R"(C:\temp\a.txt)"</code> allocate heap memory or have any runtime overhead compared to <code>"C:\\temp\\a.txt"</code>?</summary>

No. Both produce the exact same null-terminated `const char[15]` array in static read-only memory at compile time.

</details>

---

## Interview questions

<details><summary>What problem do C++11 raw string literals solve, and how are they represented in memory?</summary>

They eliminate the need to escape backslashes, quotes, and newlines in literals such as Windows paths, regular expressions, JSON/XML, and SQL queries. They are purely a compile-time lexical feature — in memory, a raw string literal is identical to a regular `const char[N]` string literal in static read-only storage.

</details>

<details><summary>How do you embed the character sequence <code>)"</code> inside a raw string literal?</summary>

Supply a matching custom delimiter (up to 16 characters, containing no spaces, backslashes, or parentheses) between the quotes and parentheses, e.g., `R"===(text with )" inside)==="`.

</details>

<details><summary>What happens if a raw string literal spans multiple lines inside an indented function?</summary>

Every newline and every leading space/tab inside the parentheses becomes part of the string's actual contents. Unlike regular adjacent string literals, you shouldn't indent continuation lines unless you want those spaces in the resulting string.

</details>

<details><summary>How do you write a wide or UTF-8 raw string literal?</summary>

Place the encoding prefix **before** `R`: `LR"(...)"` for `const wchar_t[]`, `u8R"(...)"` for UTF-8, `uR"(...)"` for `char16_t`, and `UR"(...)"` for `char32_t`.

</details>

---

## Related
- [Filesystem Library Basics](02-Filesystem-Library-Basics.md)
- [File I/O Basics & Stream Hierarchy](03-File-IO-Basics-and-Stream-Hierarchy.md)
- [C-Strings vs std::string](../08-More-Cpp-Goodies/02-C-Strings-vs-std-string.md)
