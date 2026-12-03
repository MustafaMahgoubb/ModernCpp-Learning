---
tags: [cpp, cpp/templates, cpp/templates/non-type-parameters]
aliases: [NTTP, non-type template parameter, constant template argument]
course: "12 - Templates"
videos: "4. Non-type Template Arguments; related example in 9. Class Templates"
---
# Non-Type Template Arguments
> [!TIP]
> **TL;DR**: A non-type template parameter represents a compile-time value rather than a type. Its argument must satisfy the language's constant-template-argument rules. It can shape types and array extents, allowing the compiler to specialize behavior and storage for values such as a fixed capacity.

**Contents**
1. The problem — runtime sizes and repeated arguments
2. Non-type parameters
3. Array references
4. NTTP versus `constexpr`

## Part 1: The problem — values can be part of a type

A function that accepts an array as a pointer usually needs a separate size argument. The caller can accidentally pass the wrong size. A template can bind the array extent into the function's type-level information.

## Part 2: What a non-type template parameter is

```cpp
template <int Size>
void PrintSize() {
    static_assert(Size > 0, "Size must be positive");
    int buffer[Size];
}

PrintSize<3>();
```

`Size` is a value parameter, not a type parameter. Its value is known during template instantiation and can be used where a compile-time constant is required. Different values produce different specializations, such as `PrintSize<3>` and `PrintSize<8>`.

The course demonstrates integral values, `sizeof(...)`, addresses, references, null pointer values, and enumerators as possible constant arguments. The exact permitted categories have evolved across C++ standards; modern C++ also supports additional structural types as non-type template parameters.

## Part 3: Capture an array's extent

```cpp
#include <cstddef>

template <typename T, std::size_t N>
int Sum(const T (&array)[N]) {
    int result = 0;
    for (std::size_t i = 0; i < N; ++i)
        result += array[i];
    return result;
}

int values[] = {1, 2, 3, 4};
auto total = Sum(values); // N is deduced as 4
```

`T (&array)[N]` is a reference to an array of `N` elements of type `T`. Because the function takes an array reference, the array does not decay to a pointer at this parameter boundary, so its extent remains available for deduction. `N` becomes a non-type template argument.

This is the principle behind array overloads such as `std::begin` and `std::end`: the extent is part of the function template's parameter pattern.

## Part 4: NTTP versus `constexpr`

These concepts are related but not interchangeable:

| Concept | Role |
|---|---|
| Non-type template parameter | A value parameter in a template declaration; its argument participates in specialization identity |
| `constexpr` variable | Declares a variable usable in constant expressions when its initializer and type satisfy the rules |
| `constexpr` function | Can participate in constant evaluation when called in a constant-expression context and its operations permit it |

```cpp
constexpr int capacity = 16;

template <int N>
struct Buffer { int data[N]; };

Buffer<capacity> b; // constexpr value supplied as an NTTP
```

`constexpr` makes a value eligible for constant evaluation; it does not itself create a template parameter. `N` is the template parameter. `capacity` is an expression used as its argument.

> [!NOTE]
> The course examples target older C++ rules. If a project uses C++17/20/23, the permitted non-type template parameter types are broader than the original C++11 integral/enum/pointer/reference model. Check the project's language standard before assuming a particular class or object can be used as an NTTP.

## Pitfalls

| Pitfall | Fix |
|---|---|
| Passing an ordinary automatic local variable as an NTTP | Use a valid constant expression or a permitted static address/value |
| Passing an array by pointer and expecting its extent to be deduced | Take a reference to the array: `T (&)[N]` |
| Thinking `constexpr` and NTTP mean the same thing | One is a constant-evaluation facility; the other is a template parameter category |
| Forgetting that values affect specialization identity | `Buffer<8>` and `Buffer<16>` are different types |

## Summary

- NTTPs parameterize templates with compile-time values.
- The value can be used in array extents and compile-time decisions.
- Array references preserve the array bound for deduction.
- `constexpr` values can be supplied as NTTP arguments, but `constexpr` is not itself an NTTP.

## Check yourself

<details><summary>Why can `Sum(values)` deduce the array length?</summary>

The parameter is a reference to an array of `N` elements. The array does not decay to a pointer, so `N` can be deduced.

</details>

<details><summary>Are `Buffer<8>` and `Buffer<16>` the same type?</summary>

No. The non-type template argument is part of the specialization identity, so they are distinct types.

</details>

<details><summary>Does `constexpr` automatically make a function template parameter?</summary>

No. `constexpr` supports constant evaluation. The template parameter must still be declared explicitly, such as `template<int N>`.

</details>

## Interview questions

<details><summary>What is a non-type template parameter?</summary>

It is a template parameter whose argument is a compile-time value rather than a type or template. It is useful for fixed sizes, compile-time policies, and values that should distinguish template specializations.

</details>

<details><summary>Why use an array reference parameter in a generic array function?</summary>

An array reference retains the array's extent in the parameter type, allowing the compiler to deduce the bound as a non-type template argument instead of requiring a separate runtime size argument.

</details>

<details><summary>How is an NTTP different from a `constexpr` variable?</summary>

An NTTP is a parameter in a template declaration and its argument contributes to the specialization. A `constexpr` variable is an object whose value can be used in constant expressions; it may be supplied as the NTTP argument.

</details>

<details><summary>Why are NTTPs useful for embedded systems?</summary>

They can encode fixed capacities, channel counts, register widths, or buffer extents into types at compile time, enabling static storage layouts and compile-time validation without a runtime size field.

</details>

## Related

- [Function Templates & Instantiation](01-Function-Templates-and-Instantiation.md)
- [Class Templates](06-Class-Templates.md)
- [Type Traits & static_assert](10-Type-Traits-and-static-assert.md)
