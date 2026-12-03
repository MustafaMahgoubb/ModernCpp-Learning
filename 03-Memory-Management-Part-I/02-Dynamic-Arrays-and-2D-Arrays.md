---
tags: [cpp, cpp/memory]
aliases: ["new[]", "delete[]", Dynamic arrays, 2D arrays, Dynamic strings, Array of pointers]
course: "03 - Memory Management Part I"
videos: "3. Dynamic Memory Allocation III (new[]) · 4. Dynamic Memory Allocation IV (2D arrays)"
---

# Dynamic Arrays: `new[]`, Strings and 2D Arrays

> [!TIP]
> **TL;DR**: `new int[n]` allocates an array on the heap; free it with **`delete[]`**, never plain `delete` (that's undefined behavior). For C strings, allocate **one extra byte** for the `'\0'`. A dynamic 2D array is usually an **array of row pointers**, each pointing to its own row: one `new[]` per row plus one for the pointer array, freed with the same number of `delete[]`s in reverse. In modern C++, `std::vector` and `std::string` do all of this for you.

**Contents**
1. `new[]` and `delete[]`
2. Why `delete[]` must match `new[]`
3. Dynamic strings
4. 2D arrays: stack vs heap
5. Building a 2D array on the heap

---

## Part 1: `new[]` and `delete[]`

```cpp
int* p = new int[5];              // 5 uninitialized ints
for (int i = 0; i < 5; ++i)
    p[i] = i;                     // use like an array

int* q = new int[5]{1, 2, 3, 4, 5};   // C++11: initialized at allocation
int* z = new int[5]{};                // all zeros

delete[] p;                       // empty brackets: no size
delete[] q;
delete[] z;
p = nullptr;                      // only needed if p is used later
```

```
 stack            heap
 ┌───────┐       ┌────┬────┬────┬────┬────┐
 │ p ────┼─────► │ 0  │ 1  │ 2  │ 3  │ 4  │   20 contiguous bytes
 └───────┘       └────┴────┴────┴────┴────┘
```

The size can be a **runtime value** (`new int[userCount]`), which is the main reason to use dynamic arrays. Stack arrays need a compile-time size.

Usually you don't know all the values at allocation time, so a loop fills them; use `{...}` when you do.

---

## Part 2: Why `delete[]` must match `new[]`

The course says plain `delete` "may delete only the first element". It's worse: mixing them is **undefined behavior**. Here's why, measured with GCC on 64-bit Linux:

```cpp
struct T { int x; ~T() {} };     // has a destructor
T* a = new T[5];
```

```
operator new[] asked for 28 bytes -> 0x...2b0
array starts at 0x...2b8, count stored before it: 5
```

For types with a destructor, `new[]` allocates **8 extra bytes** in front of the array to remember the element count (an "array cookie"), so `delete[]` knows how many destructors to call:

```
 0x...2b0  ┌──────────────┐ ← the block the allocator gave out
           │ count = 5    │   hidden "cookie" (8 bytes)
 0x...2b8  ├──────────────┤ ← the pointer you get back: a
           │ T[0]         │
           │ T[1] ...     │   5 × 4 bytes
           │ T[4]         │
           └──────────────┘
```

- `delete[] a` → reads the count at `a - 8`, calls 5 destructors, frees the block starting at `0x...2b0` ✅
- `delete a` → calls **one** destructor and tries to free `0x...2b8`, an address the allocator never handed out → heap corruption / crash ❌

For trivial types like `int`, no cookie is stored, so the mistake often *seems* to work. It's still undefined behavior. Always match: `new` ↔ `delete`, `new[]` ↔ `delete[]`.

---

## Part 3: Dynamic strings

A C string needs one byte more than its visible length, for the terminating `'\0'`:

```cpp
const char* src = "C++";           // 3 characters + '\0'
char* p = new char[4];             // ✅ 4 bytes, not 3
strcpy(p, src);                    // copies "C++" AND the '\0'
std::cout << p << "\n";
delete[] p;
```

```
 p ──► ┌────┬────┬────┬────┐
       │ C  │ +  │ +  │ \0 │   without the 4th byte, strcpy writes past the end
       └────┴────┴────┴────┘   (buffer overflow), and printing runs on until it finds a 0
```

Typical form: `new char[strlen(src) + 1]`.

> [!NOTE]
> In the course, Visual Studio rejects `strcpy` as unsafe (warning C4996, treated as an error) and the code switches to `strcpy_s(dest, size, src)`. That's a **Microsoft** check, not a standard deprecation. `strcpy_s` belongs to optional Annex K of C11, which glibc (Linux) doesn't provide. Portable options: `strncpy`/`snprintf` with explicit sizes, or simply **`std::string`**, which manages its own memory.

---

## Part 4: 2D arrays: stack vs heap

A stack 2D array is **one contiguous block**; `[row][col]` is just arithmetic:

```cpp
int data[2][3] = {
    {1, 2, 3},     // row 0
    {4, 5, 6}      // row 1
};
data[0][1];        // 2  →  element at offset (0 * 3 + 1)
```

```
 memory: ┌───┬───┬───┬───┬───┬───┐
         │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │      row 0 then row 1, back to back
         └───┴───┴───┴───┴───┴───┘
```

On the heap, the common approach builds each row separately.

---

## Part 5: Building a 2D array on the heap

```cpp
int rows = 2, cols = 3;

int** data = new int*[rows];          // ① array of row POINTERS
for (int r = 0; r < rows; ++r)
    data[r] = new int[cols]{};        // ② one array per row

data[0][1] = 2;                       // works like a real 2D array
```

```
 stack                 heap
 ┌──────────┐         ┌──────────┐       ┌───┬───┬───┐
 │ data ────┼───────► │ data[0] ─┼─────► │ 0 │ 2 │ 0 │   row 0
 └──────────┘         ├──────────┤       └───┴───┴───┘
  int**               │ data[1] ─┼──┐    ┌───┬───┬───┐
                      └──────────┘  └──► │ 0 │ 0 │ 0 │   row 1
                       int* array        └───┴───┴───┘
```

How `data[0][1]` is evaluated:

```
 data[0]     → the int* stored in the pointer array → address of row 0
 data[0][1]  → second int of row 0
```

### Freeing: reverse order, same count

```cpp
for (int r = 0; r < rows; ++r)
    delete[] data[r];                 // ② free each row first
delete[] data;                        // ① then the pointer array
```

If you freed the pointer array first, you'd lose the row addresses and leak every row. **Number of `delete[]`s = number of `new[]`s.**

<details>
<summary><b>Extra: a single-block alternative</b></summary>

One contiguous allocation is faster (one `new`, better cache behavior) and simpler to free:

```cpp
int* data = new int[rows * cols]{};
data[r * cols + c] = 2;               // compute the index yourself
delete[] data;
```

Or, in modern C++:

```cpp
std::vector<std::vector<int>> grid(rows, std::vector<int>(cols));   // rows of vectors
std::vector<int> flat(rows * cols);                                  // one block
// freed automatically: no delete at all
```

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `delete` on memory from `new[]` | `delete[]` |
| `new char[strlen(s)]` | `+ 1` for `'\0'` |
| Freeing the pointer array before the rows | Rows first, then the array |
| Mismatched count of `new[]`/`delete[]` | One `delete[]` per `new[]` |
| Doing this by hand in modern code | `std::vector`, `std::string` |

## Summary

- `new T[n]` / `delete[] p`: always matched. Size can be a runtime value.
- `new[]` may store a hidden element count before the array; plain `delete` gets it wrong.
- C strings: allocate `strlen + 1`.
- Heap 2D array = array of row pointers + one array per row; free rows, then the pointer array.

---

## Check yourself

<details>
<summary>1. How many <code>new[]</code> calls does a 4×10 array of row pointers need? How many <code>delete[]</code>?</summary>

5 each: one for the pointer array, four for the rows.

</details>

<details>
<summary>2. Why does <code>delete[]</code> need no size, while <code>new[]</code> does?</summary>

The allocator remembers the block size, and for types with destructors `new[]` stores the element count just before the array, so `delete[]` can find both.

</details>

<details>
<summary>3. <code>char* p = new char[3]; strcpy(p, "abc");</code> What's wrong?</summary>

`"abc"` needs 4 bytes with the `'\0'`; `strcpy` writes one byte past the allocation (buffer overflow).

</details>

## Interview questions

<details>
<summary>What's the difference between <code>delete</code> and <code>delete[]</code>? What if you mix them?</summary>

`delete` destroys one object and frees it; `delete[]` calls the destructor for each element (using the stored count) and frees the whole block, possibly starting before the returned pointer. Mixing them is undefined behavior: wrong number of destructors and a wrong address passed to the deallocator, leading to leaks or heap corruption.

</details>

<details>
<summary>How do you allocate a 2D array dynamically?</summary>

Either an array of row pointers (`int** a = new int*[rows]` + `new int[cols]` per row; free rows then the array), or one contiguous block of `rows*cols` with manual indexing `a[r*cols + c]`. In modern C++, use `std::vector` (nested or flat) to avoid manual memory management.

</details>

<details>
<summary>Why prefer <code>std::vector</code> over <code>new[]</code>?</summary>

It knows its size, frees itself (RAII), can grow, supports bounds-checked access with `.at()`, and copies/moves correctly. Manual `new[]` arrays require tracking the size separately and freeing exactly once with `delete[]`.

</details>

---

## Related
- [Dynamic Memory: malloc vs new](01-Dynamic-Memory-malloc-vs-new.md)
- [Pointers](../02-Basic-Language-Facilities/05-Pointers.md)
- [Section 07: Smart pointers & dynamic arrays](../07-Memory-Management-Part-II/README.md)
