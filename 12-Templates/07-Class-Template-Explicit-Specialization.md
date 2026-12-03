---
tags: [cpp, cpp/templates, cpp/templates/class-specialization]
aliases: [class template full specialization, member function specialization]
course: "12 - Templates"
videos: "10. Class Template Explicit Specialization - Part I; 11. Class Template Explicit Specialization - Part II"
---
# Class Template Explicit Specialization
> [!TIP]
> **TL;DR**: A class-template explicit specialization provides a complete alternate class definition for one exact set of template arguments. Use it when the primary class's data representation or several operations are unsuitable. If only one member function needs different behavior, specialize that member instead of duplicating the entire class.

**Contents**
1. The problem — generic representation can be unsuitable
2. Full class specialization
3. Specialize one member function

## Part 1: The problem — pointer-to-pointer surprise

The course's `PrettyPrinter<T>` stores a pointer to `T` and exposes `Print()` and `GetData()`. For ordinary values, `T*` is natural. But when `T = char*`, the stored type becomes `char**`; the constructor and accessor now require pointer-to-pointer semantics. Treating C strings as ordinary values becomes awkward, and dereferencing once prints only one character if the stored pointer is instead changed to `char*`.

## Part 2: Full specialization for C strings

```cpp
template <typename T>
class PrettyPrinter {
    T* data_;
public:
    explicit PrettyPrinter(T* data) : data_(data) {}
    void Print() const { std::cout << '{' << *data_ << '}'; }
    T* GetData() const { return data_; }
};

template <>
class PrettyPrinter<const char*> {
    const char* data_;
public:
    explicit PrettyPrinter(const char* data) : data_(data) {}
    void Print() const { std::cout << '{' << data_ << '}'; }
    const char* GetData() const { return data_; }
};
```

The specialization begins with `template<>`, then names the exact specialized class `PrettyPrinter<const char*>`. It is a complete class definition: members, storage, and operations can all differ from the primary template.

## Part 3: Specialize only a member when possible

The vector example in the course has a narrower problem: the generic `GetData()` interface is acceptable, but streaming a `std::vector<int>` directly is not supported by the standard library. The class can remain generic while only `Print()` is specialized.

```cpp
#include <vector>
#include <iostream>

template <typename T>
class PrettyPrinter {
    T* data_;
public:
    explicit PrettyPrinter(T* p) : data_(p) {}
    void Print() const { std::cout << *data_; }
};

template <>
void PrettyPrinter<std::vector<int>>::Print() const {
    for (const auto& item : *data_) std::cout << item << ' ';
}
```

The member specialization is defined at namespace scope, not inside the class body. In a real header-based project, arrange declarations/definitions to avoid multiple-definition and specialization-after-instantiation problems.

> [!NOTE]
> The course demonstrates `char*`; this note uses `const char*` because string literals have const-qualified character-array types and should not be treated as mutable storage. If the API must support both `char*` and `const char*`, decide whether both need special handling.

## Pitfalls

| Pitfall | Fix |
|---|---|
| Specializing the class when only one operation differs | Consider specializing only that member function |
| Defining an explicit member specialization inside the class | Define it at namespace scope |
| Forgetting pointer indirection changes for `T = char*` | Write out the substituted types (`T*` becomes `char**`) |
| Using a specialization after the primary was already instantiated | Declare the specialization before relevant uses |

## Summary

- Full specialization replaces the class definition for one exact argument set.
- A member-function specialization changes only that member's implementation.
- The correct specialization choice depends on whether representation or only behavior must change.

## Check yourself

<details><summary>Why does `T*` become `char**` when `T` is `char*`?</summary>

Substitution is literal: replacing `T` with `char*` in `T*` produces `char**`.

</details>

<details><summary>When should you specialize the entire class?</summary>

When the type requires a different representation, interface, or multiple member implementations—not merely one different operation.

</details>

<details><summary>Where is an explicit member-function specialization defined?</summary>

At namespace scope, with the explicit-specialization syntax and the fully qualified class-template specialization.

</details>

## Interview questions

<details><summary>What is explicit specialization of a class template?</summary>

It is a complete alternate definition of a class template for a specific set of template arguments, introduced with `template<>`.

</details>

<details><summary>How do full class specialization and member specialization differ?</summary>

Full specialization replaces the entire class definition for the chosen arguments. Member specialization replaces only one member's implementation while the rest of the primary class template remains in use.

</details>

<details><summary>Why might a generic printer fail for `std::vector<int>`?</summary>

The generic implementation may attempt to stream the vector object directly, but `std::vector` has no standard stream insertion operator. A specialized printer can iterate over its elements.

</details>

<details><summary>What design decision does the `PrettyPrinter` example teach?</summary>

Specialize at the narrowest useful level: replace the whole class when the representation/API is unsuitable, and specialize only a member when just one operation differs.

</details>

## Related

- [Explicit Specialization](02-Explicit-Specialization.md)
- [Class Template Partial Specialization](08-Class-Template-Partial-Specialization.md)
- [Class Templates](06-Class-Templates.md)
