---
tags: [cpp, cpp/goodies, moc]
aliases: [Section 8, More C++ Goodies]
course: "08 - More C++ Goodies"
---

# 08 · More C++ Goodies

Everyday modern C++ tools: scoped enums, `std::string` and string streams, user-defined literals, `constexpr`, `std::initializer_list`, `std::vector`, and unions.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [Enums: Unscoped and Scoped](01-Enums-Unscoped-and-Scoped.md) | restricted values, `enum class`, underlying type |
| 02 | [C-Style Strings vs std::string](02-C-Strings-vs-std-string.md) | four C-string bugs, the `std::string` toolbox, SSO |
| 03 | [String Streams](03-String-Streams.md) | building and parsing text, `to_string`, `stoi` |
| 04 | [User-Defined Literals](04-User-Defined-Literals.md) | `32.0_mi`, literal operators, standard literals |
| 05 | [constexpr](05-constexpr.md) | compile-time values and functions, `const` vs `constexpr` |
| 06 | [std::initializer_list](06-std-initializer_list.md) | brace lists into your own containers, the hidden array |
| 07 | [std::vector Basics](07-std-vector-Basics.md) | size/capacity/growth (measured), iterators, `erase`/`insert` |
| 08 | [Unions](08-Unions.md) | shared memory, active member, placement `new`, `std::variant` |

## Course videos → notes

<details>
<summary>Which video is covered where</summary>

| Video | Note |
|---|---|
| 1. Enums – Part I (Basics) | 01 |
| 2. Enums – Part II (Scoped Enums) | 01 |
| 3. Strings – Part I (Raw Strings) | 02 |
| 4. Strings – Part II (std::string) | 02 |
| 5. Strings – Part III (String Streams) | 03 |
| 6. User-Defined Literals | 04 |
| 7. Constant Expressions – constexpr | 05 |
| 8. std::initializer_list | 06 |
| 9. Dynamic Array (std::vector) | 07 |
| 10. Union – I | 08 |
| 11. Union – II | 08 |

</details>

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- Enums restrict values; `enum class` scopes names and blocks implicit `int` conversion; `: type` sets the size.
- C strings: manual size, `+1` for `'\0'`, `delete[]`, dangling returns. `std::string` does it all; `.c_str()` for C APIs; `find` → `npos` (max `size_t`).
- String streams: `<<` to build, `.str()` to get; `while (ss >> x)` to parse; reset with `str("")` + `clear()`.
- UDLs: `Type operator"" _suffix(long double / unsigned long long / const char*...)`; `_` required; global functions.
- `constexpr` variable = compile-time constant; `constexpr` function = compile-time when possible. C++11 one `return`, C++14 relaxed. `const` = read-only only.
- Brace list → `std::initializer_list` (pointer + size over a const array); give containers an `initializer_list` constructor.
- `vector`: contiguous, grows by reallocation (GCC ×2), invalidates iterators; `[]`/`at`/iterators; `erase`/`insert` take iterators.
- Union: members share memory, one active; class members need placement `new` + manual destructor; prefer `std::variant`.

</details>
