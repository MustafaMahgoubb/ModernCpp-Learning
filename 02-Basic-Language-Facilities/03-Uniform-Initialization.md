---
tags: [cpp, cpp/basics, cpp/cpp11]
aliases: [Uniform initialization, Brace initialization, List initialization, Value initialization, Direct initialization, Copy initialization, Most vexing parse, Narrowing]
course: "02 - Basic Language Facilities"
videos: "9. Uniform Initialization (C++11)"
---

# Uniform Initialization (C++11)

> [!TIP]
> **TL;DR**: Before C++11, scalars, arrays and objects each had their own initialization syntax. C++11 lets you initialize **anything with braces** `{}`. Benefits: one syntax everywhere, `{}` with nothing inside gives a **zero/default value**, it **blocks narrowing** (`int x{3.7};` is an error), and it avoids the **most vexing parse** (`Widget w();` declares a function). Trap: if a class has an `initializer_list` constructor, braces prefer it (`vector<int>{3,4}` has 2 elements, `vector<int>(3,4)` has 3).

| Kind | Syntax | Result |
|---|---|---|
| **Value** initialization | `int x{};` | zero / default value |
| **Direct** initialization | `int x{5};` `int x(5);` `std::string s("hi");` | initialized with the value |
| **Copy** initialization | `int x = 5;` `std::string s = "hi";` | initialized from the value (may involve a conversion/copy) |
| **Aggregate** initialization | `int arr[3] = {1, 2, 3};` `Point p{1, 2};` | element by element |

**Contents**
1. The problem: many syntaxes before C++11
2. Braces everywhere
3. Advantage 1: forced initialization
4. Advantage 2: no narrowing
5. Advantage 3: no most vexing parse
6. The `initializer_list` trap

---

## Part 1: The problem: many syntaxes before C++11

```cpp
int a1;                       // uninitialized
int a2 = 0;                   // copy initialization (scalar)
int a3(5);                    // direct initialization (scalar, rare)
std::string s1;               // default constructor runs → "" (but int a1 stays garbage!)
std::string s2("C++");        // direct initialization (object)
char d1[8];                   // uninitialized array
char d2[8] = {'\0'};          // aggregate initialization
char d3[8] = {'a', 'b', 'c'};
char d4[8] = "abc";           // copy initialization from a string literal
```

Each kind of type needed different syntax, and forgetting to initialize was easy.

---

## Part 2: Braces everywhere

```cpp
int b1{};               // value initialization → 0
int b2{5};              // direct initialization → 5
char e1[8]{};           // all elements → '\0'
char e2[8]{"Hello"};    // direct initialization of an array
std::string s{"C++"};

int* p1 = new int{};             // heap int → 0
int* p2 = new int{42};           // heap int → 42
char* p3 = new char[8]{};        // heap array → all zero
char* p4 = new char[8]{"Hello"}; // heap array with values: not possible before C++11
```

The same `{}` works for scalars, arrays, structs, classes and heap objects.

> [!TIP]
> The course's advice: copy initialization with `=` is fine and natural for primitive types (`int count = 0;`). For **user-defined types**, prefer braces.

---

## Part 3: Advantage 1: forced initialization

Empty braces always give a defined value: `0`, `0.0`, `false`, `nullptr`, or the default constructor for classes.

```
 int a;      →  ┌───────────┐          int a{};   →  ┌───────────┐
                │ garbage ?? │                        │ 0         │
                └───────────┘                        └───────────┘
```

---

## Part 4: Advantage 2: no narrowing

A **narrowing conversion** may lose information: `double → int` (drops the fraction), `int → char` (value may not fit), `long long → int`...

```cpp
float f = 3.7f;
int a = f;          // compiles silently: a = 3
int b(f);           // compiles silently: b = 3
int c{f};           // ❌ narrowing: diagnosed
int d{3.7};         // ❌ error
char ch{300};       // ❌ error: 300 doesn't fit in char
```

> [!NOTE]
> **Compiler differences (measured):** for a **constant** that doesn't fit (`int d{3.7}`, `char ch{300}`), GCC, Clang and MSVC all give an **error**. For a non-constant variable (`int c{f}`), MSVC (as in the course) and Clang give an error, but **GCC only warns** (`-Wnarrowing`). Add `-Werror=narrowing` to make GCC strict too.

---

## Part 5: Advantage 3: no most vexing parse

```cpp
int b2();        // ❌ NOT a variable! Declares a FUNCTION named b2, taking nothing, returning int
std::string s(); // same: a function returning std::string

int b3{};        // ✅ a variable, value 0
std::string t{}; // ✅ an empty string
```

The C++ grammar says: if something can be read as a function declaration, it is one. Beginners write `T x();` meaning "default-initialize x" and get confusing errors later when using `x`. Braces can't be read as a function declaration. (GCC warns: `empty parentheses were disambiguated as a function declaration [-Wvexing-parse]`.)

---

## Part 6: The `initializer_list` trap

If a class has a constructor taking `std::initializer_list`, **braces prefer it**:

```cpp
std::vector<int> v1(3, 4);   // (count, value) → {4, 4, 4}   size 3
std::vector<int> v2{3, 4};   // initializer_list → {3, 4}    size 2
std::vector<int> v3{};       // empty braces → default constructor → empty
```

Rule: with containers, `()` means "size/count arguments", `{}` means "these are the elements".

`auto` with braces also behaves specially:

```cpp
auto a{5};        // int (C++17)
auto b = {5};     // std::initializer_list<int>  ← surprise
auto c = {1, 2};  // std::initializer_list<int>
auto d{1, 2};     // ❌ error: direct-list-init with auto needs exactly one element
```

Details: [std::initializer_list](../08-More-Cpp-Goodies/README.md) (Section 08) and [auto](08-auto.md).

<details>
<summary><b>Extra: uniform initialization vs initializer list vs member initializer list</b></summary>

Three different things with similar names:

| Name | What it is | Looks like |
|---|---|---|
| **Uniform initialization** | a **syntax**: initialize anything with `{}` | `int x{5};` |
| **`std::initializer_list`** | a **type** carrying a list of values into a constructor/function | `std::vector<int> v{1, 2, 3};` |
| **Member initializer list** | a **part of a constructor** that initializes members before the body | `Sensor(int i) : id(i) {}` |

They often appear together:

```cpp
class Dashboard {
    const int screenId;
    std::vector<int> gauges;
public:
    Dashboard(int id)
        : screenId{id},          // member initializer list + brace syntax (narrowing-checked)
          gauges{10, 20, 30}     // ... + vector's initializer_list constructor
    {}
};
```

The member initializer list is covered in [Section 06](../06-Operator-Overloading/README.md) (Initialization vs Assignment).

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `T x();` meant as a default-initialized object | `T x{};` or `T x;` |
| `vector<int> v{10};` meant "10 elements" | `vector<int> v(10);` |
| `auto x = {5};` expecting an `int` | `auto x = 5;` or `auto x{5};` |
| GCC only warns on narrowing from a variable | `-Werror=narrowing` |

## Summary

- `{}` initializes everything: scalars, arrays, structs, classes, heap objects.
- `T x{};` → zero/default value. `T x{v};` → direct initialization.
- Braces reject narrowing and can't be parsed as function declarations.
- Braces prefer `initializer_list` constructors.

---

## Check yourself

<details>
<summary>1. What's in <code>int arr[5]{1, 2};</code>?</summary>

`{1, 2, 0, 0, 0}`: remaining elements are value-initialized to 0.

</details>

<details>
<summary>2. What does <code>std::string s();</code> declare?</summary>

A function named `s` taking no arguments and returning `std::string` (most vexing parse).

</details>

<details>
<summary>3. Size of <code>std::vector&lt;int&gt; v{5};</code> and of <code>std::vector&lt;int&gt; w(5);</code>?</summary>

`v` has 1 element (5); `w` has 5 elements (all 0).

</details>

## Interview questions

<details>
<summary>What is uniform (brace) initialization and what are its advantages?</summary>

C++11 syntax that initializes any type with braces. Advantages: one consistent syntax, guaranteed value-initialization with empty braces, compile-time rejection of narrowing conversions, and immunity to the most vexing parse. Caveat: it prefers `std::initializer_list` constructors.

</details>

<details>
<summary>What is the most vexing parse?</summary>

A rule of the C++ grammar: anything that can be interpreted as a function declaration is one. `Widget w();` declares a function, and `Widget w(Gadget());` declares a function taking a function pointer. Brace initialization (`Widget w{};`) avoids it.

</details>

<details>
<summary>What is a narrowing conversion?</summary>

An implicit conversion that may lose information: floating to integer, a wider integer to a narrower one, or a value that doesn't fit the target type. Brace initialization forbids it.

</details>

<details>
<summary>Difference between copy initialization and direct initialization?</summary>

Direct (`T x(a);` / `T x{a};`) considers all constructors, including `explicit` ones. Copy (`T x = a;`) only considers non-explicit constructors and conversions, so it can fail where direct initialization works. For primitive types they behave the same.

</details>

---

## Related
- [Primitive Types, Variables & Basic I/O](02-Primitive-Types-Variables-and-IO.md)
- [auto](08-auto.md)
- [Range-based for loop](09-Range-Based-For-Loop.md)
