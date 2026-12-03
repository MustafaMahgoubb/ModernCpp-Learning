---
tags: [cpp, cpp/classes, cpp/cpp11]
aliases: ["= default", "= delete", Defaulted functions, Deleted functions, Non-copyable class]
course: "04 - Classes & Objects"
videos: "12. Default & Deleted Functions (C++11)"
---

# `= default` and `= delete` (C++11)

> [!TIP]
> **TL;DR**: `= default` asks the compiler to generate a special member function it would otherwise skip, e.g. the default constructor after you've written a parameterized one: `Integer() = default;`. `= delete` forbids a function: delete the copy constructor and copy assignment to make a class **non-copyable**, or delete an overload to **block unwanted argument types** (`void SetValue(float) = delete;`). Calling a deleted function is a compile error.

**Contents**
1. `= default`: bring back a generated function
2. Which functions can be defaulted
3. `= delete`: forbid copying
4. `= delete`: forbid specific argument types

---

## Part 1: `= default`: bring back a generated function

```cpp
class Integer {
    int m_Value{0};                    // default member initializer does the work
public:
    Integer(int value) : m_Value(value) {}
};

Integer i1;       // ❌ error: no matching function for call to 'Integer::Integer()'
Integer i2(5);    // ✅
```

Writing `Integer(int)` stopped the compiler from generating a default constructor. Writing an empty `Integer() {}` works, but C++11 has a clearer way:

```cpp
class Integer {
    int m_Value{0};
public:
    Integer() = default;               // "compiler, generate the usual default constructor"
    Integer(int value) : m_Value(value) {}
};

Integer i1;       // ✅ m_Value = 0 (from the default member initializer)
```

The compiler writes the function (visible as a `call Integer::Integer` in disassembly). Advantages over `{}`: it states intent, and the result keeps the properties of a generated function (it can be `constexpr`/`noexcept`/trivial, which matters for performance and some library optimizations).

---

## Part 2: Which functions can be defaulted

Only functions the compiler knows how to generate, the **special member functions**:

| Function | Example |
|---|---|
| Default constructor | `Integer() = default;` |
| Copy constructor | `Integer(const Integer&) = default;` |
| Copy assignment | `Integer& operator=(const Integer&) = default;` |
| Move constructor / move assignment (C++11) | `Integer(Integer&&) = default;` |
| Destructor | `~Integer() = default;` |
| Comparison operators (C++20) | `bool operator==(const Integer&) const = default;` |

```cpp
void Foo() = default;   // ❌ error: 'void Integer::Foo()' cannot be defaulted
```

Defaulting something the compiler would generate anyway still has uses: documenting intent, or restoring a function that another declaration suppressed (e.g. writing a destructor suppresses the implicit **move** operations; see [Section 05](../05-Move-Semantics/README.md)).

---

## Part 3: `= delete`: forbid copying

Some objects must not be copied: a file handle, a mutex, a hardware driver, a unique owner of memory. Not declaring a copy constructor isn't enough, because the compiler generates one. Delete it:

```cpp
class Integer {
public:
    Integer() = default;
    Integer(const Integer&) = delete;              // no copy construction
    Integer& operator=(const Integer&) = delete;   // no copy assignment
};

Integer i1;
Integer i2(i1);   // ❌ error: use of deleted function 'Integer::Integer(const Integer&)'
                  //    (MSVC: attempting to reference a deleted function)
i1 = i2;          // ❌ error as well
```

Delete **both**: deleting only the copy constructor still allows `a = b;`.

> [!NOTE]
> Before C++11 the trick was declaring the copy operations `private` and never defining them. Errors then appeared late (access error, or a link error from inside the class). `= delete` gives a clear compile error at the call.

---

## Part 4: `= delete`: forbid specific argument types

Unlike `= default`, `= delete` works on **any** function:

```cpp
class Integer {
    int m_Value{0};
public:
    void SetValue(int value) { m_Value = value; }
    void SetValue(float) = delete;        // block floats
};

Integer i;
i.SetValue(5);       // ✅
i.SetValue(6.2f);    // ❌ error: use of deleted function 'void Integer::SetValue(float)'
```

Without the deleted overload, `SetValue(6.2f)` compiles (maybe with a warning) and silently stores 6. With it, overload resolution picks the **exact match** `SetValue(float)`, which is deleted, so compilation fails.

Deleted functions **take part in overload resolution**; they just can't be called. The same trick works for free functions:

```cpp
void Process(int id);
void Process(double) = delete;     // catch accidental doubles
template <typename T> void Process(T) = delete;   // allow ONLY int, block everything else
```

<details>
<summary><b>Real scenarios</b></summary>

- **Non-copyable resource classes:** `std::unique_ptr`, `std::mutex`, `std::thread`, `std::ifstream` all delete copying. A driver class owning a peripheral (`class Uart { Uart(const Uart&) = delete; ... };`) should too: two copies would both try to configure and close the same hardware.
- **Preventing dangerous conversions:** `void SetPwmDuty(uint8_t percent); void SetPwmDuty(int) = delete;` forces callers to pass the right type.
- **Disallowing heap allocation:** `static void* operator new(std::size_t) = delete;` makes `new Widget` a compile error (stack-only objects).

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `Integer() {}` leaving members uninitialized | `= default` + default member initializers |
| Deleting only the copy constructor | Also delete `operator=` |
| `= default` on a normal member function | Only special members (and C++20 comparisons) |
| Making copy operations `private` (old style) | `= delete` |

## Summary

- `= default`: generate a special member function the compiler would otherwise not provide (or document that it should).
- Only special member functions (and C++20 comparisons) can be defaulted.
- `= delete`: forbid any function. Delete copy constructor + copy assignment for non-copyable types.
- Deleted overloads block unwanted argument types at compile time.

---

## Check yourself

<details>
<summary>1. A class declares only <code>Widget(int)</code> and <code>Widget() = default;</code>. Is <code>Widget w;</code> valid?</summary>

Yes. The defaulted constructor is generated.

</details>

<details>
<summary>2. Why is a deleted overload better than simply not writing it?</summary>

Without it, the argument converts implicitly to an existing overload (`float → int`) and compiles silently. With it, the exact match is chosen and rejected at compile time.

</details>

<details>
<summary>3. Can a deleted copy constructor still be called inside the class's own member functions?</summary>

No. A deleted function can't be called from anywhere, unlike the old private-copy trick.

</details>

## Interview questions

<details>
<summary>What do <code>= default</code> and <code>= delete</code> do?</summary>

`= default` explicitly requests the compiler-generated implementation of a special member function (or a C++20 comparison operator). `= delete` declares a function that exists for overload resolution but can't be used; any call or reference is a compile error.

</details>

<details>
<summary>How do you make a class non-copyable?</summary>

Declare `T(const T&) = delete;` and `T& operator=(const T&) = delete;`. Usually you then provide move operations if transfer of ownership makes sense (like `unique_ptr`). Pre-C++11: private, undefined copy operations, or inheriting from a non-copyable base like `boost::noncopyable`.

</details>

<details>
<summary>What's the difference between <code>T() {}</code> and <code>T() = default;</code>?</summary>

Both give a default constructor, but `{}` is user-provided: the class isn't trivially default-constructible and may lose `constexpr`/aggregate/trivial properties. `= default` (on the first declaration) keeps the generated function's properties. Value-initialization (`T t{};`) also zero-initializes members only with the defaulted version.

</details>

---

## Related
- [Copy Constructor & Rule of 3](05-Copy-Constructor-and-Rule-of-3.md)
- [Constructors, Destructors & Initialization](02-Constructors-Destructors-and-Initialization.md)
- [Function Overloading](../02-Basic-Language-Facilities/10-Function-Overloading-and-Name-Mangling.md)
