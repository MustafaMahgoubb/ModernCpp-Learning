---
tags: [cpp, cpp/goodies, cpp/strings]
aliases: [stringstream, istringstream, ostringstream, sstream, to_string, stoi, String formatting, String parsing]
course: "08 - More C++ Goodies"
videos: "5. Strings – Part III (String Streams)"
---

# String Streams

> [!TIP]
> **TL;DR**: A string stream (`<sstream>`) works exactly like `cin`/`cout`, but reads from and writes to an **internal string buffer** instead of the keyboard/console. **Write** (`<<`) into an `ostringstream`/`stringstream` to build formatted text (for a GUI, a log, a file name) and get it with `.str()`. **Read** (`>>`) from an `istringstream`/`stringstream` to parse numbers out of text, looping with `while (ss >> x)`. For single values, C++11 offers `std::to_string(n)` and `std::stoi`/`stof`/`stod`...

**Contents**
1. The problem: formatting text outside the console
2. The three classes
3. Building strings
4. Parsing strings
5. Quick conversions: `to_string` and `stoi`

---

## Part 1: The problem: formatting text outside the console

```cpp
int a = 5, b = 10, sum = a + b;
std::cout << "Sum of " << a << " & " << b << " is: " << sum;   // fine on the console
```

But to show the same text in a GUI text box, a log file or a CAN diagnostic message, you need it **as a string**:

```cpp
std::string output = "Sum of " + a + " & " + b;   // ❌ error: can't add an int to a string literal
```

Integers don't convert to strings automatically.

---

## Part 2: The three classes

| Class | Operators | Use |
|---|---|---|
| `std::ostringstream` | `<<` only | build a string |
| `std::istringstream` | `>>` only | parse a string |
| `std::stringstream` | `<<` and `>>` | both |

```
 cout:          values ──<<──► console
 stringstream:  values ──<<──► [ internal string buffer ] ──>>──► values
                                       │  .str()  ▲ .str("...")
                                       ▼          │
                                    std::string (copy in / out)
```

---

## Part 3: Building strings

```cpp
#include <sstream>

std::stringstream ss;
ss << "Sum of " << a << " & " << b << " is: " << sum;   // same syntax as cout
std::string text = ss.str();                           // "Sum of 5 & 10 is: 15"
```

`str()` has two overloads:
- `ss.str()` → returns a **copy** of the buffer,
- `ss.str("new text")` → **replaces** the buffer.

### Reusing a stream: empty the buffer

```cpp
ss.str("");          // empty the buffer
ss.clear();          // reset the error/eof flags (doesn't empty the buffer!)
ss << sum;
std::string s = ss.str();    // "15"
```

> [!NOTE]
> Without emptying it first, `ss << sum` appends to the old text: the course shows the earlier sentence printed together with the number. To reset a stream fully, use **both** `str("")` (contents) and `clear()` (state flags). The name `clear()` is misleading: it only clears the flags.

Formatting manipulators work too: `ss << std::fixed << std::setprecision(2) << 3.14159;` → `"3.14"` (`<iomanip>`).

---

## Part 4: Parsing strings

```cpp
std::string data = "12 89 21 32";
std::stringstream ss;
ss.str(data);              // or: std::istringstream ss{data};

int a;
while (ss >> a) {          // ✅ the extraction itself is the condition
    std::cout << a << ",";
}
// 12,89,21,32,
```

### Why not `while (!ss.fail())`?

```cpp
while (!ss.fail()) {
    ss >> a;
    std::cout << a << ",";
}
// 12,89,21,32,32,      ← last number printed TWICE (measured)
```

The fail bit is set only **after** a read fails. The 5th iteration's `ss >> a` fails (nothing left), `a` keeps its old value 32, and it's printed anyway.

`ss >> a` returns the stream itself, and streams convert to `bool` (an `explicit operator bool`, see [Type Conversions](../06-Operator-Overloading/06-Type-Conversions.md)): `false` once a read has failed. Putting the read **in** the condition checks the result of the read you're about to use.

<details>
<summary><b>Real scenario: parsing a text protocol line</b></summary>

```cpp
// GPS NMEA-like line: "$GPGGA,123519,4807.038,N,01131.000,E"
std::istringstream line{"$GPGGA,123519,4807.038,N,01131.000,E"};
std::string field;
std::vector<std::string> fields;
while (std::getline(line, field, ','))   // getline with a delimiter splits on commas
    fields.push_back(field);
// fields[1] = "123519", fields[2] = "4807.038", ...
double lat = std::stod(fields[2]);
```

</details>

---

## Part 5: Quick conversions: `to_string` and `stoi`

C++11 added simple functions for single values:

```cpp
std::string s1 = std::to_string(15);      // "15"   (overloads for all arithmetic types)
std::string s2 = std::to_string(3.5);     // "3.500000"  (fixed 6 decimals)

int    i = std::stoi("123");              // string → int
long   l = std::stol("123456");
float  f = std::stof("2.5");
double d = std::stod("2.5");
```

`stoi` and friends **throw** `std::invalid_argument` if there's no number at the start, and `std::out_of_range` if it doesn't fit (exceptions: Section 10).

> [!TIP]
> C++17 `std::from_chars`/`std::to_chars` (`<charconv>`) are faster, don't allocate, don't throw and ignore locale: a good fit for embedded and performance-critical parsing. C++20 `std::format` is a modern alternative for building formatted strings.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `"text" + number` | `ostringstream`, `std::to_string`, or `std::format` |
| Reusing a stream without emptying it | `ss.str(""); ss.clear();` |
| Thinking `clear()` empties the buffer | It only resets flags |
| `while (!ss.fail()) { ss >> x; use(x); }` | `while (ss >> x) { use(x); }` |
| `stoi` on bad input without handling exceptions | `try`/`catch`, or `from_chars` |

## Summary

- String streams = iostreams over an internal string buffer.
- `<<` builds text; `.str()` gets it; `.str("")` + `.clear()` resets.
- `>>` parses; loop with `while (ss >> x)`.
- `std::to_string` / `std::stoi`, `stod`... for single conversions.

---

## Check yourself

<details>
<summary>1. What does <code>ss.clear()</code> do to the buffer's contents?</summary>

Nothing: it resets the error state flags. Use `ss.str("")` to empty the contents.

</details>

<details>
<summary>2. Why does the <code>!fail()</code> loop print the last number twice?</summary>

The failure is only detected by the read that fails; that iteration still prints the unchanged variable before the loop condition is checked again.

</details>

<details>
<summary>3. Which class would you use only to parse?</summary>

`std::istringstream` (read-only); `std::stringstream` also works.

</details>

## Interview questions

<details>
<summary>What are string streams used for?</summary>

Formatting values into a `std::string` with stream syntax (`ostringstream`), and parsing values out of a string (`istringstream`), e.g. splitting lines, converting text to numbers, building log messages or file names.

</details>

<details>
<summary>How do you convert between strings and numbers in C++?</summary>

`std::to_string` and `std::stoi`/`stol`/`stof`/`stod` (C++11), string streams, or `std::to_chars`/`std::from_chars` (C++17, fastest, non-throwing). C++20 `std::format` for formatted output.

</details>

<details>
<summary>What's the correct way to read values in a loop from a stream?</summary>

Use the extraction in the loop condition: `while (stream >> value) { ... }`. The stream's boolean conversion reports whether that extraction succeeded, so the body never sees a failed read.

</details>

---

## Related
- [C-Style Strings vs std::string](02-C-Strings-vs-std-string.md)
- [Primitive Types, Variables & Basic I/O](../02-Basic-Language-Facilities/02-Primitive-Types-Variables-and-IO.md)
- [Type Conversions](../06-Operator-Overloading/06-Type-Conversions.md)
