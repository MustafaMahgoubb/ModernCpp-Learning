---
tags: [cpp, cpp/memory, cpp/smart-pointers, moc]
aliases: [Section 7, Memory Management Part II, Smart pointers]
course: "07 - Memory Management Part II"
---

# 07 · Memory Management – Part II (Smart Pointers)

Replacing manual `new`/`delete` with the standard smart pointers: unique ownership, shared ownership, non-owning observers, custom deleters, arrays, and the make functions.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [unique_ptr](01-unique_ptr.md) | sole owner, move-only, zero overhead, the API, passing to functions |
| 02 | [shared_ptr](02-shared_ptr.md) | shared ownership, control block, reference count traced |
| 03 | [weak_ptr & Circular References](03-weak_ptr-and-Circular-References.md) | observing without owning, `lock()`, breaking cycles (measured leak and fix) |
| 04 | [Custom Deleters & Dynamic Arrays](04-Custom-Deleters-and-Dynamic-Arrays.md) | `free`/`fclose` deleters, size cost, `unique_ptr<T[]>` |
| 05 | [make_unique & make_shared](05-make_unique-and-make_shared.md) | no `new`, one allocation for `make_shared` (measured), limitations |

## Course videos → notes

<details>
<summary>Which video is covered where</summary>

| Video | Note |
|---|---|
| 1. Raw Pointers | 01 |
| 2. std::unique_ptr | 01 |
| 3. Sharing Pointers | 02 |
| 4. Sharing std::unique_ptr | 02 |
| 5. std::shared_ptr | 02 |
| 6. Weak Ownership | 03 |
| 7. std::weak_ptr Internals | 03 |
| 8. Circular References | 03 |
| 9. Deleter | 04 |
| 10. Dynamic Arrays | 04 |
| 11. Make Functions | 05 |

</details>

## Choosing a smart pointer

```
 Do you need a heap object at all?      ── no ──► stack object / std::vector / std::array
            │ yes
 One clear owner?                       ── yes ─► std::unique_ptr   (default)
            │ no
 Several parts must keep it alive?      ── yes ─► std::shared_ptr
            │
 Only observing, or a back-reference that would create a cycle? ──► std::weak_ptr
```

| | `unique_ptr` | `shared_ptr` | `weak_ptr` |
|---|---|---|---|
| Size (64-bit, measured) | 8 | 16 | 16 |
| Extra heap memory | none | control block | uses the existing control block |
| Copy | ❌ (move only) | ✅ strong +1 | ✅ weak +1 |
| Keeps the object alive | ✅ | ✅ | ❌ |
| Access | `->`, `*` | `->`, `*` | `lock()` first |
| Create with | `make_unique` | `make_shared` | from a `shared_ptr` |

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- `unique_ptr<T>`: sole owner, deleted in its destructor; `explicit` constructor; `reset`, `get`, `release`; no copies, move with `std::move`.
- Pass by value + `std::move` to transfer; by reference to let a function use/replace it; `T&`/`get()` to just use the object.
- `unique_ptr` can't be shared: moving it into one sharer empties the original.
- `shared_ptr<T>`: copies share a control block; strong count 0 → object deleted. 16 bytes; atomic counting; count is thread-safe, the object isn't.
- Never make two `shared_ptr`s from one raw pointer.
- `weak_ptr`: non-owning; `expired()`, `lock()`. Control block lives until strong and weak counts are 0.
- Cycles of `shared_ptr` leak; make the back-pointer `weak_ptr`.
- Deleters: `unique_ptr<T, D>` (type in template; function pointer adds 8 bytes), `shared_ptr` (constructor arg, type-erased).
- `unique_ptr<T[]>` / `shared_ptr<T[]>` (C++17) use `delete[]` and `[]`. Prefer `std::vector`.
- `make_unique` (C++14), `make_shared` (one allocation). No custom deleters with make functions.

</details>
