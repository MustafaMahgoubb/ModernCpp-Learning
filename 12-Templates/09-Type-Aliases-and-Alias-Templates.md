---
tags: [cpp, cpp/templates, cpp/templates/aliases]
aliases: [typedef, using alias, alias template]
course: "12 - Templates"
videos: "13. Typedef, Type Alias & Alias Templates (C++11)"
---
# Type Aliases & Alias Templates
> [!TIP]
> **TL;DR**: `typedef` and `using` introduce alternative names for existing types; they do not create distinct types. C++11's `using` syntax is easier to read for complex declarations and supports alias templates, allowing a family of related types to be named with a template parameter.

**Contents**
1. Why aliases matter
2. `typedef` and `using`
3. Alias templates

## Part 1: The problem — complex types obscure intent

Long declarations such as nested containers and function-pointer types make APIs difficult to read. An alias gives the type a meaningful name and hides implementation details, allowing the underlying type to change without rewriting every client declaration.

## Part 2: `typedef` versus `using`

```cpp
typedef unsigned int UINT;
using UINT = unsigned int;
```

Both declarations create a synonym, not a new type. The `using` form reads like a normal alias assignment and is especially clear for function pointers:

```cpp
using ErrorFn = const char* (*)(int);
// Equivalent typedef form:
typedef const char* (*ErrorFnOld)(int);
```

Aliases can name nested template types:

```cpp
using EmployeeList = std::list<Employee>;
using Teams = std::vector<EmployeeList>;
```

## Part 3: Alias templates

A `typedef` declaration cannot itself be parameterized as an alias template. C++11's `using` syntax can:

```cpp
template <typename T>
using Names = std::list<T>;

Names<std::string> stringNames;
Names<int> integerNames;
```

The alias template maps a template argument to an underlying type. It does not create a wrapper class or a distinct type; `Names<std::string>` is simply an alias for `std::list<std::string>`.

An alias can also bind part of a template's arguments:

```cpp
template <typename T>
using StringMap = std::map<std::string, T>;
```

## Pitfalls

| Pitfall | Fix |
|---|---|
| Thinking an alias creates a distinct type | Use a wrapper class or strong typedef pattern if type distinction is required |
| Trying to write a templated `typedef` | Use `template<typename T> using Name = ...` |
| Reading function pointer declarations backwards | Prefer `using` syntax and name the alias clearly |
| Assuming aliases affect object layout | An alias is only another spelling of the same type |

## Summary

- `typedef` and `using` both create type synonyms.
- `using` is often clearer for complex declarators.
- Alias templates parameterize type aliases.
- Aliases do not create distinct types or runtime objects.

## Check yourself

<details><summary>Does `using UserId = unsigned;` create a new type?</summary>

No. `UserId` is another name for `unsigned`.

</details>

<details><summary>Why can't a `typedef` declaration be templated?</summary>

The language's alias-template facility uses the C++11 `using` form, which can be preceded by a template parameter list.

</details>

<details><summary>What does `Names<int>` represent?</summary>

It is an alias for `std::list<int>`, not a new class type.

</details>

## Interview questions

<details><summary>What is the difference between `typedef` and a type alias?</summary>

Both introduce synonyms for existing types. C++11's `using` alias syntax is generally more readable and, unlike a plain typedef declaration, supports alias templates.

</details>

<details><summary>What is an alias template?</summary>

It is a templated alias declaration that maps template arguments to an underlying type, such as `template<class T> using Vec = std::vector<T>`.

</details>

<details><summary>When would you use an alias in embedded code?</summary>

To give semantic names to register widths, callback signatures, fixed container types, or platform-specific types while keeping the underlying implementation detail centralized. If strong type separation is required, an alias alone is insufficient.

</details>

<details><summary>How do aliases differ from wrapper classes?</summary>

An alias is exactly the same type under another name. A wrapper class is a distinct type and can enforce invariants, restrict operations, or provide explicit conversions.

</details>

## Related

- [Class Templates](06-Class-Templates.md)
- [Type Traits & static_assert](10-Type-Traits-and-static-assert.md)
