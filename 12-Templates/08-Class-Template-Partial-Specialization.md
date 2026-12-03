---
tags: [cpp, cpp/templates, cpp/templates/partial-specialization]
aliases: [partial specialization, array smart pointer specialization]
course: "12 - Templates"
videos: "12. Class Template Partial Specialization"
---
# Class Template Partial Specialization
> [!TIP]
> **TL;DR**: Full specialization fixes every template argument; partial specialization fixes only part of the pattern or constrains the shape of an argument. The compiler selects the most specialized matching class-template pattern. It is useful when a family of types—such as all array types—needs different representation or operations.

**Contents**
1. The problem — one type family needs different behavior
2. Specializing one parameter
3. Array smart-pointer specialization
4. Selection model

## Part 1: The problem — runtime branching is not always the right abstraction

The `PrettyPrinter<T, Columns>` example adds a non-type parameter representing display width. A common device configuration may use 80 columns and benefit from a different implementation. A runtime `if (Columns == 80)` works, but a class-template partial specialization can select a different class implementation at compile time.

## Part 2: Fix one parameter, leave another generic

```cpp
template <typename T, int Columns>
class PrettyPrinter {
public:
    void Print(const T& value) const {
        // generic formatting
    }
};

template <typename T>
class PrettyPrinter<T, 80> {
public:
    void Print(const T& value) const {
        // formatting optimized for 80 columns
    }
};
```

The primary template has two parameters. The partial specialization fixes `Columns` to `80` but keeps `T` generic. It therefore matches `PrettyPrinter<int, 80>`, `PrettyPrinter<std::string, 80>`, and other types at that width.

## Part 3: Specialize for array types

The course's `SmartPointer<T>` owns a dynamically allocated single object and uses `delete`. That design is wrong for an allocated array: arrays require `delete[]`, and array access should use `operator[]` rather than the single-object dereference interface.

```cpp
template <typename T>
class SmartPointer {
    T* ptr_;
public:
    explicit SmartPointer(T* p) : ptr_(p) {}
    ~SmartPointer() { delete ptr_; }
    T& operator*() const { return *ptr_; }
    T* operator->() const { return ptr_; }
};

template <typename T>
class SmartPointer<T[]> {
    T* ptr_;
public:
    explicit SmartPointer(T* p) : ptr_(p) {}
    ~SmartPointer() { delete[] ptr_; }
    T& operator[](std::size_t i) const { return ptr_[i]; }
};
```

`SmartPointer<T[]>` is a partial specialization for array types. The element type `T` remains generic, but the argument pattern is constrained to an unbounded array type. The specialization can provide different operators and the correct destruction operation.

> [!WARNING]
> This is a teaching example, not a production smart pointer. It omits copy/move ownership rules and can double-delete if copied. Prefer `std::unique_ptr<T>` for a single object and `std::unique_ptr<T[]>` for a dynamically allocated array unless a custom ownership abstraction is genuinely required.

## Part 4: How specialization selection works

The compiler compares the requested template arguments against the primary template and available partial specializations. A matching partial specialization is preferred over the primary when it is more specialized. If multiple partial specializations are equally viable and neither is more specialized, the use can be ambiguous.

| Requested type | Selected pattern |
|---|---|
| `SmartPointer<int>` | Primary `SmartPointer<T>` |
| `SmartPointer<int[]>` | Partial specialization `SmartPointer<T[]>` |
| `PrettyPrinter<float, 80>` | Partial specialization `PrettyPrinter<T, 80>` |
| `PrettyPrinter<float, 40>` | Primary `PrettyPrinter<T, Columns>` |

## Pitfalls

| Pitfall | Fix |
|---|---|
| Calling a specialization “full” when some parameters remain generic | If any template parameters remain open, it is partial specialization |
| Using `delete` for a dynamically allocated array | Use `delete[]` or a standard array-owning abstraction |
| Copying the teaching smart pointer | Define ownership semantics or use standard smart pointers |
| Expecting function templates to support partial specialization | Function templates cannot be partially specialized; use overloads instead |

## Summary

- Partial specialization fixes only part of the template pattern.
- It can specialize a non-type value such as `Columns = 80`.
- `T[]` partial specialization distinguishes array ownership and access semantics.
- The compiler selects the most specialized matching class-template pattern.

## Check yourself

<details><summary>Why is `PrettyPrinter<T, 80>` partial rather than full specialization?</summary>

The second parameter is fixed, but the first parameter `T` remains a template parameter.

</details>

<details><summary>Why does an array smart pointer need a different destructor?</summary>

Memory allocated with `new[]` must be released with `delete[]`; using scalar `delete` is undefined behavior.

</details>

<details><summary>Can a function template be partially specialized?</summary>

No. Function templates support explicit specialization but not partial specialization. Use function overloading or constraints to express a subset of function-template cases.

</details>

## Interview questions

<details><summary>Differentiate full and partial specialization.</summary>

Full specialization supplies concrete arguments for all template parameters. Partial specialization leaves one or more parameters generic while restricting the pattern, such as fixing one value or matching an array type.

</details>

<details><summary>How does the compiler choose a partial specialization?</summary>

It matches the requested arguments against the primary template and all partial specializations, then selects the most specialized viable pattern. Ambiguous equally specialized matches make the use ill-formed.

</details>

<details><summary>Why use `SmartPointer<T[]>`?</summary>

Array ownership requires `delete[]` and array indexing. A partial specialization lets the same template family provide array-specific destruction and access semantics.

</details>

<details><summary>What is the alternative to partial specialization for function templates?</summary>

Use overloads (and, in modern C++, constraints/concepts) to express different function-template cases.

</details>

## Related

- [Class Template Explicit Specialization](07-Class-Template-Explicit-Specialization.md)
- [Class Templates](06-Class-Templates.md)
- [Non-Type Template Arguments](03-Non-Type-Template-Arguments.md)
