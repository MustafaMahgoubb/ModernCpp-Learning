---
tags: [cpp, cpp/memory, moc]
aliases: [Section 3, Memory Management Part I, Dynamic memory]
course: "03 - Memory Management Part I"
---

# 03 · Memory Management – Part I

Where a program's memory lives, and how to allocate and free heap memory by hand in C (`malloc`) and C++ (`new`), including arrays and 2D arrays. Part II ([Section 07](../07-Memory-Management-Part-II/README.md)) replaces most of this with smart pointers.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [Dynamic Memory: Stack, Heap, malloc vs new](01-Dynamic-Memory-malloc-vs-new.md) | memory areas, `malloc` family, leaks, dangling pointers, `new`/`delete` |
| 02 | [Dynamic Arrays: new[], Strings and 2D Arrays](02-Dynamic-Arrays-and-2D-Arrays.md) | `new[]`/`delete[]` and the hidden count, `+1` for strings, arrays of row pointers |

## Course videos → notes

<details>
<summary>Which video is covered where</summary>

| Video | Note |
|---|---|
| 1. Dynamic Memory Allocation – Part I (malloc) | 01 |
| 2. Dynamic Memory Allocation – Part II (new) | 01 |
| 3. Dynamic Memory Allocation – Part III (new[]) | 02 |
| 4. Dynamic Memory Allocation – Part IV (2D arrays) | 02 |

</details>

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- Stack = automatic; data = globals/statics; heap = manual (you free it).
- `malloc(bytes)` raw, `calloc(n, size)` zeroed, `realloc` resize, `free`. Check for `NULL`. Cast `void*` in C++.
- Leak = heap memory with no pointer left. Dangling = pointer to freed memory. Null the pointer after freeing.
- `new` = size from type, typed, initializes, runs constructors, throws `bad_alloc`. `delete` runs destructors.
- `new[]` ↔ `delete[]` always. `new[]` may store an element count just before the array.
- C strings need `strlen + 1` bytes.
- Heap 2D array: `new int*[rows]` + `new int[cols]` per row; free rows first, then the pointer array.
- Modern C++: `std::vector`, `std::string`, smart pointers instead of manual `new`/`delete`.

</details>
