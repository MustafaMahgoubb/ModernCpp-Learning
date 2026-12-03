---
tags: [cpp, cpp/goodies, cpp/cpp11]
aliases: [enum, Enumerations, enum class, Scoped enums, Unscoped enums, Underlying type]
course: "08 - More C++ Goodies"
videos: "1. Enums – Part I (Basics) · 2. Enums – Part II (Scoped Enums, C++11)"
---

# Enums: Unscoped and Scoped (`enum class`)

> [!TIP]
> **TL;DR**: An **enum** is a type with a **restricted set of named values** (enumerators), so a function taking `Color` can't receive a random number. Classic (**unscoped**) enums leak their enumerator names into the surrounding scope (two enums can't both have `RED`) and convert implicitly to `int`. C++11 **scoped enums** (`enum class Color { Red, Green };`) fix both: names are accessed as `Color::Red`, and there's no implicit conversion. They also let you choose the **underlying type** (`enum class Light : char`). Prefer `enum class`.

**Contents**
1. The problem: integers as symbolic values
2. Unscoped enums
3. The problem with unscoped enums
4. Scoped enums (C++11)
5. Underlying type and values

---

## Part 1: The problem: integers as symbolic values

```cpp
#define RED   0
#define GREEN 1
const int BLUE = 2;

void FillColor(int color) {
    if (color == RED)        std::cout << "RED\n";
    else if (color == GREEN) std::cout << "GREEN\n";
    else if (color == BLUE)  std::cout << "BLUE\n";
}

FillColor(GREEN);   // readable
FillColor(42);      // compiles too: what does 42 mean? undefined behavior in practice
```

Named constants help readability, but the parameter type is still `int`, so any number is accepted.

---

## Part 2: Unscoped enums

```cpp
enum Color { RED, GREEN, BLUE };        // RED = 0, GREEN = 1, BLUE = 2

void FillColor(Color color) {
    if (color == RED) ...
}

Color c = RED;
FillColor(c);
FillColor(GREEN);
FillColor(2);                           // ❌ error: int doesn't convert to Color implicitly
FillColor(static_cast<Color>(2));       // ✅ BLUE: an explicit cast is allowed
int x = GREEN;                          // ✅ x = 1: enum → int IS implicit
```

- The **first enumerator is 0** by default; each next one is **+1**. You can assign values (`enum Color { RED = 5, GREEN, BLUE };` → 5, 6, 7).
- Enumerators are integral constants underneath.
- Casting an integer to an enum is allowed, but the value should be within the enum's range.

---

## Part 3: The problem with unscoped enums

### ① Names leak into the enclosing scope

```cpp
enum Color        { RED, GREEN, BLUE };
enum TrafficLight { RED, GREEN, YELLOW };   // ❌ error: redeclaration of 'RED'
```

Enumerators have the **same scope as the enum type** itself: global here. No other enum, variable or function can use those names.

### ② Implicit conversion to `int`

```cpp
if (RED == 0) ...           // compiles
int total = GREEN + BLUE;   // compiles: arithmetic on colors?
```

---

## Part 4: Scoped enums (C++11)

Add `class` (or `struct`):

```cpp
enum class Color        { RED, GREEN, BLUE };
enum class TrafficLight { RED, GREEN, YELLOW };   // ✅ no clash

void FillColor(Color color) {
    if (color == Color::RED) ...                   // qualified name required
}

FillColor(Color::GREEN);
FillColor(RED);                                    // ❌ error: 'RED' not declared in this scope
int x = Color::RED;                                // ❌ error: no implicit conversion
int y = static_cast<int>(Color::RED);              // ✅ explicit
```

| | Unscoped `enum` | Scoped `enum class` |
|---|---|---|
| Enumerator scope | enclosing scope (`RED`) | inside the enum (`Color::RED`) |
| Name clashes between enums | ❌ yes | ✅ none |
| Implicit → `int` | ✅ (surprising) | ❌ (`static_cast` needed) |
| `int` → enum | `static_cast` | `static_cast` |
| Default underlying type | implementation-chosen integer | `int` |
| Can choose the underlying type | ✅ (C++11) | ✅ |

---

## Part 5: Underlying type and values

```cpp
enum class Color : long { RED = 5, GREEN, BLUE };          // GREEN = 6, BLUE = 7
enum class TrafficLight : char { RED = 'c', GREEN, YELLOW }; // stores 99, 100, 101
```

Measured (GCC, 64-bit):

```
sizeof(Color, unscoped default)   = 4
sizeof(TrafficLight : char)       = 1
sizeof(Color : long)              = 8
static_cast<int>(TrafficLight::GREEN) = 100     // 'd'
```

The enum stores the **numeric** value (`'c'` is stored as 99), not a character.

<details>
<summary><b>Real scenario: register fields and protocol codes</b></summary>

Choosing the underlying type makes enums match hardware and wire formats exactly:

```cpp
enum class CanState : uint8_t { Stopped = 0, Active = 1, BusOff = 2 };
enum class GpioMode : uint32_t { Input = 0b00, Output = 0b01, AltFunc = 0b10, Analog = 0b11 };

uint32_t moder = (static_cast<uint32_t>(GpioMode::Output) << (pin * 2));
```

The explicit `static_cast` makes every place where a symbolic value turns into raw bits visible in the code.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Plain `int` parameters for a fixed set of choices | An enum type |
| Two unscoped enums sharing enumerator names | `enum class` |
| Casting arbitrary integers to an enum | Validate the range first |
| Assuming an enum's size | Specify the underlying type when size matters |

## Summary

- Enums restrict a variable to named values; `int` → enum needs a cast.
- Unscoped: names leak, implicit `int` conversion.
- `enum class`: scoped names (`Color::RED`), no implicit conversion, default underlying type `int`.
- `: type` chooses the underlying type (and size).

---

## Check yourself

<details>
<summary>1. <code>enum class Mode : uint8_t { Off, On = 10, Auto };</code> What's <code>Auto</code>'s value and the enum's size?</summary>

11, and 1 byte.

</details>

<details>
<summary>2. Why does <code>int x = Color::RED;</code> fail for an <code>enum class</code>?</summary>

Scoped enums don't convert implicitly to integers; use `static_cast<int>(Color::RED)`.

</details>

<details>
<summary>3. Why can't two unscoped enums both have an enumerator <code>RED</code>?</summary>

Unscoped enumerators are declared in the enclosing scope, so the second `RED` redeclares the same name.

</details>

## Interview questions

<details>
<summary>What's the difference between <code>enum</code> and <code>enum class</code>?</summary>

`enum class` enumerators are scoped to the enum (no name pollution or clashes), don't convert implicitly to integers, and have `int` as the default underlying type. Plain enums put enumerators in the surrounding scope and convert implicitly to integers.

</details>

<details>
<summary>Can you specify the size of an enum?</summary>

Yes, since C++11, for both kinds: `enum class E : std::uint8_t { ... };`. This also allows forward-declaring the enum (`enum class E : std::uint8_t;`).

</details>

<details>
<summary>How do you convert between an enum class and an integer?</summary>

`static_cast<int>(e)` (or `std::to_underlying(e)` in C++23) to get the integer; `static_cast<E>(n)` to go back. The value should be valid for the enum.

</details>

---

## Related
- [Type Conversions](../06-Operator-Overloading/06-Type-Conversions.md)
- [The const Qualifier](../02-Basic-Language-Facilities/07-const-Qualifier.md)
- [constexpr](05-constexpr.md)
