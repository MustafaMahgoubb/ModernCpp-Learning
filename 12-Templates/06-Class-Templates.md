---
tags: [cpp, cpp/templates, cpp/templates/class-templates]
aliases: [class template, Stack template]
course: "12 - Templates"
videos: "9. Class Templates"
---
# Class Templates
> [!TIP]
> **TL;DR**: A class template describes a family of classes parameterized by types and values. The course generalizes an integer-only `Stack` into `Stack<T, Size>`, where the element type and capacity are compile-time parameters. Those arguments are part of the resulting type, and out-of-class member definitions must repeat the template parameter list and use the full specialization name where required.

**Contents**
1. The problem — one container per element type
2. Generalizing Stack
3. Non-type capacity parameter
4. Out-of-class definitions and shorthand notation

## Part 1: The problem — duplicated containers

An integer-only stack cannot directly store floats, strings, or user-defined objects. Creating a separate class for each element type duplicates the same push/pop/top logic. A class template makes the element type a parameter.

## Part 2: Generalize the Stack

```cpp
#include <cstddef>

template <typename T>
class Stack {
    T buffer_[512];
    int top_ = -1;
public:
    void Push(const T& value) { buffer_[++top_] = value; }
    void Pop();
    const T& Top() const { return buffer_[top_]; }
    bool IsEmpty() const { return top_ == -1; }
};
```

`Stack<int>` and `Stack<std::string>` are different class-template specializations. The same source pattern is used to form both. Member functions are generally instantiated when needed; a member that is never used may not need to be instantiated.

## Part 3: Make capacity a template argument

```cpp
#include <cstddef>

template <typename T, std::size_t Size>
class Stack {
    T buffer_[Size];
    int top_ = -1;
    // Push, Pop, Top, IsEmpty...
};

Stack<float, 10> samples;
```

`Size` is a non-type template parameter. It makes the capacity part of the class specialization and allows it to determine the array extent. `Stack<float, 10>` and `Stack<float, 20>` are distinct types.

## Part 4: Member definitions outside the class

```cpp
#include <cstddef>

template <typename T, std::size_t Size>
void Stack<T, Size>::Pop() {
    --top_;
}
```

The definition repeats the template parameter declaration. The class name in the qualified member definition is `Stack<T, Size>`, because the parameters are part of the class specialization.

Inside the class definition, the injected-class-name `Stack` can be used as shorthand for the current specialization in many contexts. Outside the class, use the full form when naming the specialization. The course's factory example illustrates this distinction:

```cpp
template <typename T, std::size_t Size>
Stack<T, Size> MakeStack() {
    return Stack<T, Size>{};
}
```

A static factory member declared inside the class can use the injected-class-name for the current specialization in its return type. When defining it outside the class, qualify the full specialization.

> [!WARNING]
> The course's illustrative fixed-array stack omits production concerns such as overflow/underflow checks, object-lifetime management, and support for non-default-constructible `T`. Treat it as a template-syntax teaching example, not a complete container implementation.

## Pitfalls

| Pitfall | Fix |
|---|---|
| Writing `Stack` as if it were a complete concrete type everywhere | Supply template arguments outside the injected-class-name context |
| Forgetting template parameter declarations on out-of-class definitions | Repeat `template<typename T, ...>` before each definition |
| Assuming different capacities are the same type | Template arguments participate in type identity |
| Assuming every member body is instantiated immediately | Instantiation is generally demand-driven |
| Ignoring array element requirements | Fixed built-in arrays impose construction/lifetime constraints on `T` |

## Summary

- Class templates generalize classes over types and values.
- Template arguments are part of the resulting type.
- A non-type parameter can define compile-time capacity.
- Out-of-class member definitions repeat the template parameter list and qualify the class specialization.

## Check yourself

<details><summary>Why are `Stack<int, 10>` and `Stack<int, 20>` different types?</summary>

The non-type template argument is part of the specialization identity, so different capacities form different class-template specializations.

</details>

<details><summary>Why does an out-of-class member definition start with `template<typename T, ...>`?</summary>

The definition is still a member of a class template, so it must introduce the template parameters used to identify the specialization.

</details>

<details><summary>What is the injected-class-name?</summary>

Within a class definition, the class's own name can refer to the current specialization, allowing shorthand uses such as `Stack` instead of spelling `Stack<T, Size>` in suitable contexts.

</details>

## Interview questions

<details><summary>What is a class template?</summary>

A class template is a compile-time pattern for generating classes from template arguments, typically types and compile-time values. It is commonly used for containers and generic abstractions.

</details>

<details><summary>Are template arguments part of a class's type?</summary>

Yes. `Stack<int, 10>` and `Stack<float, 10>` are distinct types, as are `Stack<int, 10>` and `Stack<int, 20>`.

</details>

<details><summary>What changes when a member function is defined outside a class template?</summary>

The definition must repeat the template parameter declaration and qualify the member with the full class-template specialization, for example `Stack<T, Size>::Pop`.

</details>

<details><summary>Why are class templates useful in embedded software?</summary>

They can encode element type and fixed capacity at compile time, enabling reusable containers and static-size buffers without runtime type erasure or a separately stored dynamic capacity.

</details>

## Related

- [Non-Type Template Arguments](03-Non-Type-Template-Arguments.md)
- [Class Template Explicit Specialization](07-Class-Template-Explicit-Specialization.md)
- [Class Template Partial Specialization](08-Class-Template-Partial-Specialization.md)
