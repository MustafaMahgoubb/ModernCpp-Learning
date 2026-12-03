---
tags: [cpp, cpp/goodies, cpp/cpp11]
aliases: [User-defined literals, UDL, Literal operator, operator"", Custom suffixes]
course: "08 - More C++ Goodies"
videos: "6. User-Defined Literals"
---

# User-Defined Literals (C++11)

> [!TIP]
> **TL;DR**: Built-in literals already take suffixes (`5u`, `3.5f`, `10LL`). C++11 lets you define your own: `Distance d = 32.0_mi;`. Write a global **literal operator** `Distance operator"" _mi(long double v)`. The compiler turns `32.0_mi` into a call `operator"" _mi(32.0L)`. Use them to attach **units** to values, which makes code clearer and catches unit mix-ups. Rules: names start with `_` (no-underscore suffixes are reserved for the standard library), only a few parameter types are allowed (`unsigned long long`, `long double`, `const char*`, `char`...), and they must be non-member functions.

**Contents**
1. The problem: what unit is this number?
2. Writing a literal operator
3. How the compiler uses it
4. Rules
5. Standard library literals

---

## Part 1: The problem: what unit is this number?

```cpp
class Distance {
    long double m_Kilometers;
public:
    explicit Distance(long double km) : m_Kilometers(km) {}
    long double GetKm() const { return m_Kilometers; }
};

Distance d{32.0};       // 32 km? 32 miles? 32 meters? The reader can't tell
Distance d{32.0 * 1.6}; // conversion done by hand at every call site, easy to forget
```

The same problem as `Temperature t{82.5};`: Celsius or Fahrenheit?

---

## Part 2: Writing a literal operator

```cpp
Distance operator"" _mi(long double miles) {     // miles → km
    return Distance{miles * 1.6};
}
Distance operator"" _m(long double meters) {     // meters → km
    return Distance{meters / 1000};
}
```

Syntax pieces:

```
 Distance   operator""   _mi   (long double miles)
    │          │          │          │
    │          │          │          └─ the literal's value (allowed types only)
    │          │          └──────────── the suffix (must start with _)
    │          └─────────────────────── literal operator: 'operator' + empty quotes
    └────────────────────────────────── any return type (even void)
```

---

## Part 3: How the compiler uses it

```cpp
Distance d1{32.0_mi};
Distance d2{7123.0_m};
std::cout << d1.GetKm() << " " << d2.GetKm();   // 51.2 7.123  (measured)
```

```
 32.0_mi   ─── compiler rewrites ───►   operator"" _mi(32.0L)   → Distance{51.2}
```

Pure **syntactic sugar**: a normal function call, often evaluated at compile time if the operator is `constexpr`. The unit now sits right next to the number.

---

## Part 4: Rules

1. The suffix **must start with `_`**. Suffixes without it are reserved for the standard library (compilers warn or error).
2. You **can't change built-in suffixes** (`u`, `f`, `L`...).
3. Allowed parameter lists (the main ones):

| Literal kind | Parameter type | Example |
|---|---|---|
| Integer | `unsigned long long` | `42_kb` |
| Floating point | `long double` | `3.5_mi` |
| Character | `char` (also `wchar_t`, `char16_t`, `char32_t`) | `'x'_c` |
| String | `const char*, std::size_t` | `"text"_id` |
| Raw (any number, as text) | `const char*` | `0x1F_bits` |

   The widest types are used so any literal fits.
4. Literal operators must be **global (non-member)** functions, usually inside a namespace.

> [!WARNING]
> An integer literal and a floating literal need **different** operators: with only `_mi(long double)`, writing `32_mi` (no `.0`) fails. Add `Distance operator"" _mi(unsigned long long miles)` too if you want both.

<details>
<summary><b>Real scenario: units in embedded code</b></summary>

```cpp
namespace units {
    constexpr std::uint32_t operator"" _kHz(unsigned long long v) { return static_cast<std::uint32_t>(v * 1'000); }
    constexpr std::uint32_t operator"" _MHz(unsigned long long v) { return static_cast<std::uint32_t>(v * 1'000'000); }
}
using namespace units;

Spi_SetClock(8_MHz);        // instead of Spi_SetClock(8000000): no zeros to miscount
Pwm_SetFrequency(20_kHz);
```

`constexpr` literal operators are evaluated at compile time: zero runtime cost.

</details>

---

## Part 5: Standard library literals

C++14 added suffixes **without** underscores (reserved for the library). Enable them with a `using namespace`:

```cpp
using namespace std::literals;

auto s  = "hello"s;      // std::string           (<string>)
auto sv = "hello"sv;     // std::string_view      (<string_view>, C++17)
auto t  = 250ms;         // std::chrono::milliseconds (<chrono>)
auto h  = 2h + 30min;    // std::chrono durations
auto c  = 2.0 + 3.0i;    // std::complex<double>  (<complex>)
```

`std::this_thread::sleep_for(100ms);` reads exactly like its meaning, and passing seconds where milliseconds were expected becomes a type error.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Suffix without `_` | Start with `_` |
| `32_mi` with only a `long double` operator | Add an `unsigned long long` overload |
| Literal operator as a member function | Make it a free function (in a namespace) |
| Forgetting `using namespace std::literals` for `"..."s`, `ms` | Add it (in function scope or `.cpp`) |

## Summary

- `Type operator"" _suffix(param)`; `123_suffix` → call of that function.
- Suffixes start with `_`; parameters limited to `unsigned long long`, `long double`, `const char*` (+size), char types.
- Non-member functions; make them `constexpr` for compile-time evaluation.
- Std literals: `s`, `sv`, `ms`, `h`, `i`... via `using namespace std::literals`.

---

## Check yourself

<details>
<summary>1. What does the compiler generate for <code>2.5_mi</code>?</summary>

A call `operator"" _mi(2.5L)`.

</details>

<details>
<summary>2. Why is the parameter <code>long double</code> rather than <code>double</code>?</summary>

The language only allows the widest types (`long double` for floating literals, `unsigned long long` for integers), so any literal value fits without loss.

</details>

<details>
<summary>3. Why must user suffixes start with an underscore?</summary>

Suffixes without an underscore are reserved for the standard library (like `s`, `ms`, `i`), to avoid clashes with current and future standard literals.

</details>

## Interview questions

<details>
<summary>What are user-defined literals and why use them?</summary>

A C++11 feature letting you define custom suffixes via literal operators (`operator"" _suffix`). They attach meaning, usually units, to literal values, improve readability and type safety (a `Distance` instead of a raw `double`), and can be `constexpr` for zero runtime cost.

</details>

<details>
<summary>What parameter types can a literal operator take?</summary>

`unsigned long long` (integers), `long double` (floating point), `char`/`wchar_t`/`char8_t`/`char16_t`/`char32_t` (characters), a pointer to those plus `std::size_t` (string literals), `const char*` alone (raw numeric literal), or a template parameter pack of chars (literal operator template).

</details>

---

## Related
- [constexpr](05-constexpr.md)
- [C-Style Strings vs std::string](02-C-Strings-vs-std-string.md)
- [Operator Overloading Basics](../06-Operator-Overloading/01-Operator-Overloading-Basics.md)
