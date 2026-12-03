---
tags: [cpp, cpp/memory, cpp/smart-pointers]
aliases: [Custom deleter, Deleter, unique_ptr deleter, shared_ptr deleter, "unique_ptr<T[]>", Smart pointer arrays]
course: "07 - Memory Management Part II"
videos: "9. Deleter · 10. Dynamic Arrays"
---

# Custom Deleters & Dynamic Arrays

> [!TIP]
> **TL;DR**: Smart pointers don't call `delete` directly; they call a **deleter**, which by default does `delete p`. For resources that aren't freed with `delete` (`malloc` → `free`, `FILE*` → `fclose`, a file descriptor → `close`, a driver handle → `Release()`), supply your own. With `unique_ptr`, the deleter's **type** is the 2nd template argument (`std::unique_ptr<int, Free>`); with `shared_ptr` you just pass it to the constructor. Prefer function objects/lambdas: they keep `unique_ptr` at 8 bytes (a function pointer makes it 16). For arrays, use the **`T[]`** form (`std::unique_ptr<int[]>`, `std::shared_ptr<int[]>` in C++17): it calls `delete[]` and provides `operator[]`. Usually `std::vector` is better.

**Contents**
1. The problem: not everything is freed with `delete`
2. Custom deleters with `unique_ptr`
3. Custom deleters with `shared_ptr`
4. The problem with arrays
5. The `T[]` form

---

## Part 1: The problem: not everything is freed with `delete`

```cpp
int* p = (int*)malloc(4);
*p = 100;
std::unique_ptr<int> sp{p};    // destructor will call 'delete p'
```

It may *appear* to work, but `malloc`'d memory must be released with `free`; `delete` on it is **undefined behavior**. Same issue for other resources:

| Resource | Acquired with | Released with |
|---|---|---|
| C heap memory | `malloc` | `free` |
| C file | `fopen` | `fclose` |
| POSIX file / device | `open` | `close` |
| Arrays | `new[]` | `delete[]` |
| Vendor / OS handles | `CreateX()` | `DestroyX()` |

---

## Part 2: Custom deleters with `unique_ptr`

A **deleter** is any callable taking the pointer: a function object, a function, or a lambda.

### ① Function object (recommended)

```cpp
struct Free {
    void operator()(int* p) const {
        free(p);
        std::cout << "pointer freed\n";
    }
};

std::unique_ptr<int, Free> p{(int*)malloc(4), Free{}};   // type as 2nd template argument
*p = 100;
// end of scope → Free{}(p) → "pointer freed"
```

(A function object is a class with `operator()`; see [Global Overloads](../06-Operator-Overloading/03-Global-Overloads-Stream-Operators-and-friend.md).)

### ② Plain function

```cpp
void MallocFree(int* p) { free(p); }

std::unique_ptr<int, void (*)(int*)> p{(int*)malloc(4), MallocFree};   // type = function pointer type
```

### ③ Lambda

```cpp
auto closer = [](FILE* f) { if (f) fclose(f); };
std::unique_ptr<FILE, decltype(closer)> file{fopen("log.txt", "w"), closer};
std::fprintf(file.get(), "temp=25\n");
// end of scope (or early return) → fclose
```

### Size: why prefer function objects / lambdas

Measured (GCC, 64-bit):

| Type | `sizeof` |
|---|---|
| `std::unique_ptr<int>` | 8 |
| `std::unique_ptr<int, Free>` (empty function object) | **8** |
| `std::unique_ptr<int, void(*)(int*)>` | **16** |

An empty class (or captureless lambda) has no data, so the compiler stores nothing for it. A function pointer must be stored next to the object pointer, doubling the size.

---

## Part 3: Custom deleters with `shared_ptr`

The deleter is **not** part of the type; pass it to the constructor:

```cpp
std::shared_ptr<int> p1{(int*)malloc(4), Free{}};
std::shared_ptr<int> p2{(int*)malloc(4), MallocFree};
std::shared_ptr<FILE> f{fopen("log.txt", "w"), [](FILE* f) { if (f) fclose(f); }};
```

The deleter is stored in the **control block** ("type-erased"), so `sizeof(std::shared_ptr<int>)` stays 16 whatever the deleter, and `shared_ptr`s with different deleters have the same type.

| | `unique_ptr` | `shared_ptr` |
|---|---|---|
| Where the deleter goes | template argument **and** constructor | constructor only |
| Stored in | the `unique_ptr` object | the control block |
| Affects the type | ✅ | ❌ |

<details>
<summary><b>Real scenario: RAII for driver handles</b></summary>

A POSIX file descriptor is an `int`, not a pointer, so a smart pointer doesn't fit well. A tiny RAII class is cleaner:

```cpp
class Fd {
    int fd_;
public:
    explicit Fd(const char* path) : fd_(::open(path, O_RDWR)) {}
    ~Fd() { if (fd_ >= 0) ::close(fd_); }
    Fd(const Fd&) = delete;
    Fd& operator=(const Fd&) = delete;
    int get() const { return fd_; }
};

Fd spi{"/dev/spidev0.0"};    // closed automatically on every exit path
```

Pointer-style vendor SDK handles (`CanDevice* dev = CAN_Open(0); ... CAN_Close(dev);`) fit a deleter directly: `std::unique_ptr<CanDevice, decltype(&CAN_Close)> dev{CAN_Open(0), &CAN_Close};` (a function-pointer deleter: 16 bytes; wrap `CAN_Close` in a function object to keep it at 8).

</details>

---

## Part 4: The problem with arrays

```cpp
std::unique_ptr<int> p{new int[5]{1, 2, 3, 4, 5}};
p[0] = 10;            // ❌ error: unique_ptr<int> has no operator[]
p.get()[0] = 10;      // works, but clumsy
// end of scope: 'delete p' on memory from new[] → undefined behavior
```

Two problems: the wrong `delete`, and no subscript operator. A custom deleter could fix the first, but not the second.

---

## Part 5: The `T[]` form

```cpp
std::unique_ptr<int[]> p{new int[5]{1, 2, 3, 4, 5}};   // empty brackets in the type
p[0] = 10;                                            // ✅ operator[]
// end of scope → delete[] ✅
```

The `T[]` version is a **partial specialization** of `unique_ptr` (templates: Section 12): a different implementation that provides `operator[]` and uses `delete[]`, but no `->` or `*`.

`shared_ptr<int[]>` and its `operator[]` were added in **C++17**:

```cpp
std::shared_ptr<int[]> s{new int[5]{1, 2, 3, 4, 5}};   // needs -std=c++17
s[0] = 10;
```

> [!TIP]
> Prefer containers: **`std::vector<int>`** for a dynamic array (knows its size, can grow, copies correctly), **`std::array<int, N>`** for a fixed size. `unique_ptr<T[]>` is useful when you need a fixed-size heap buffer whose size is only known at runtime and you don't want vector's extra capacity field, e.g. a DMA buffer. The ownership rules (unique vs shared) are the same as for single objects.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Smart pointer with default deleter on `malloc`/`fopen` resources | Custom deleter |
| Function-pointer deleter in `unique_ptr` | Function object / lambda (no size cost) |
| `unique_ptr<int>` holding `new int[n]` | `unique_ptr<int[]>` |
| `shared_ptr<int[]>` before C++17 | C++17, or a `delete[]` deleter |
| Using smart-pointer arrays where a `vector` fits | `std::vector` |

## Summary

- Smart pointers release resources through a deleter (default: `delete`).
- `unique_ptr<T, D>`: deleter type in the template; empty deleters cost nothing, function pointers add 8 bytes.
- `shared_ptr<T>`: deleter passed to the constructor, stored in the control block, not part of the type.
- `unique_ptr<T[]>` / `shared_ptr<T[]>` (C++17): `delete[]` and `operator[]`.
- Prefer `std::vector` / `std::array` for arrays.

---

## Check yourself

<details>
<summary>1. Why does a function-pointer deleter make <code>unique_ptr</code> 16 bytes?</summary>

The `unique_ptr` must store the function pointer (which function to call) next to the object pointer. An empty function object has no state to store.

</details>

<details>
<summary>2. Can two <code>shared_ptr&lt;int&gt;</code>s with different deleters be stored in the same vector?</summary>

Yes. The deleter isn't part of `shared_ptr`'s type; it lives in the control block.

</details>

<details>
<summary>3. What two things does <code>unique_ptr&lt;int[]&gt;</code> fix compared to <code>unique_ptr&lt;int&gt;</code> for arrays?</summary>

It calls `delete[]` instead of `delete`, and provides `operator[]`.

</details>

## Interview questions

<details>
<summary>What is a custom deleter and when do you need one?</summary>

A callable the smart pointer invokes instead of `delete` when releasing its resource. Needed for resources acquired with something other than `new`: `malloc`, `fopen`, OS/driver handles, objects from custom allocators or pools, or to add behavior (logging) on release.

</details>

<details>
<summary>How do custom deleters differ between <code>unique_ptr</code> and <code>shared_ptr</code>?</summary>

For `unique_ptr` the deleter type is a template parameter, stored inside the object (zero-size if empty), so it's part of the type. For `shared_ptr` the deleter is passed at construction and stored type-erased in the control block, so it doesn't affect the type or the `shared_ptr`'s size.

</details>

<details>
<summary>How do you manage a dynamic array with a smart pointer?</summary>

`std::unique_ptr<T[]>` (or `std::make_unique<T[]>(n)`), and `std::shared_ptr<T[]>` since C++17. They use `delete[]` and provide `operator[]`. In most cases `std::vector` is the better choice.

</details>

---

## Related
- [unique_ptr](01-unique_ptr.md)
- [shared_ptr](02-shared_ptr.md)
- [make_unique & make_shared](05-make_unique-and-make_shared.md)
- [Dynamic Arrays: new[]](../03-Memory-Management-Part-I/02-Dynamic-Arrays-and-2D-Arrays.md)
