---
tags: [cpp, cpp/file-io, cpp/streams]
aliases: [File I/O basics, ifstream, ofstream, fstream, ios_base open modes]
course: "11 - File Input & Output"
videos: "3. File IO - Part I (Basics)"
---

# File I/O Basics & Stream Hierarchy

> [!TIP]
> **TL;DR**: C++ file I/O uses three RAII stream classes in `<fstream>`: **`std::ofstream`** (write), **`std::ifstream`** (read), and **`std::fstream`** (read + write), all inheriting from the same `ios_base` / `basic_ios` / `istream` / `ostream` hierarchy as `std::cin`/`std::cout` and `std::stringstream`. Open files via the constructor or `.open()`, combine `std::ios` open modes with `|`, and rely on the stream's destructor to flush and close the file automatically.

| Class | Direction | Default open mode | Creates missing file? |
|---|---|---|---|
| `std::ofstream` | Output (write) | `std::ios::out` (implies `trunc`) | Yes |
| `std::ifstream` | Input (read) | `std::ios::in` | No (sets `failbit`) |
| `std::fstream` | Input & Output | `std::ios::in \| std::ios::out` | **No** (unless `trunc` or `app` is set) |

**Contents**
1. The problem: unifying console, string, and file I/O with safe resource cleanup
2. The C++ stream class hierarchy
3. Open modes (`std::ios_base::openmode`)
4. Reading and writing text files (`ofstream` / `ifstream`)

---

## Part 1: The problem — C `FILE*` vs. unified RAII streams

C's `fopen` / `fprintf` / `fscanf` / `fclose` has three pain points:
1. **Manual closing:** Forgetting `fclose(fp)` on an early `return` or thrown exception leaks OS file descriptors and can drop buffered writes.
2. **No type safety:** `fprintf`/`fscanf` format specifiers (`%d`, `%s`, `%lld`) are unchecked at runtime and cause buffer overflows or UB on mismatch.
3. **Separate APIs:** Console (`printf`), string buffers (`snprintf`), and files (`fprintf`) all require separate functions.

C++ `<fstream>` solves all three: file streams are **type-safe**, share the exact same `<<` / `>>` / `std::getline` interface as `std::cin`/`std::cout` and `std::stringstream`, and close themselves automatically via **RAII** when destroyed.

---

## Part 2: The C++ stream class hierarchy

Every stream class in C++ is actually a typedef for a template (`std::basic_ifstream<char>` → `std::ifstream`) inheriting from a single hierarchy — using **virtual inheritance** at `ios` to avoid the diamond problem in `iostream` / `fstream` / `stringstream`:

```
                       ┌────────────────────┐
                       │    std::ios_base   │  open modes, formatting flags (hex, fixed...)
                       └─────────┬──────────┘
                                 │
                       ┌─────────▼──────────┐
                       │   std::ios         │  (basic_ios<char>) stream state flags, streambuf*
                       └────┬──────────┬────┘
              virtual       │          │       virtual
              ┌─────────────┘          └─────────────┐
              ▼                                      ▼
      ┌───────────────┐                      ┌───────────────┐
      │ std::istream  │  (cin, >>, getline)  │ std::ostream  │  (cout, <<, put)
      └───┬───────┬───┘                      └───┬───────┬───┘
          │       │       ┌──────────────┐       │       │
          │       └──────►│std::iostream │◄──────┘       │
          │               └──┬────────┬──┘               │
          ▼                  ▼        ▼                  ▼
  ┌──────────────┐  ┌─────────────┐ ┌──────────────┐  ┌──────────────┐
  │std::ifstream │  │std::fstream │ │stringstream  │  │std::ofstream │
  │istringstream │  └─────────────┘ └──────────────┘  │ostringstream │
  └──────────────┘                                    └──────────────┘
```

Because `std::ofstream` **is-a** `std::ostream` and `std::ifstream` **is-a** `std::istream`:
- Any function taking `std::ostream&` works identically with `std::cout`, `std::ofstream`, and `std::ostringstream`!
- Any class with overloaded `operator<<` / `operator>>` automatically works with files without extra code.

### Underneath: `std::filebuf` buffering
Each file stream wraps an internal **`std::filebuf`** buffer (typically 4–8 KiB in user space):

```
  out << "Hello world\n"
         │
         ▼
  ┌─────────────────────────┐   flush / buffer full / close() / ~ofstream()   ┌────────────┐
  │ User-space filebuf      │ ──────────────────────────────────────────────► │ OS kernel  │
  │ (in-RAM buffer)         │         single write() / WriteFile() syscall    │ disk file  │
  └─────────────────────────┘                                                 └────────────┘
```

Buffering batches many tiny `<<` writes into a single OS system call — vastly faster than unbuffered syscalls. `std::endl` writes `'\n'` **and forces an immediate flush**; prefer `'\n'` inside loops and let the buffer flush naturally (or flush once at the end).

---

## Part 3: Open modes (`std::ios_base::openmode`)

Open modes are bitmask constants defined in `std::ios_base` (commonly accessed as `std::ios::...`) and combined with bitwise OR (`|`):

| Mode flag | Meaning |
|---|---|
| `std::ios::in` | Open for **reading** (default for `ifstream` and `fstream`) |
| `std::ios::out` | Open for **writing** (default for `ofstream` and `fstream`) |
| `std::ios::trunc` | **Discard** existing contents on open (default when opening `ofstream` with `out` alone) |
| `std::ios::app` | **Append**: seek to end **before every single write** (cannot overwrite earlier bytes) |
| `std::ios::ate` | **At end**: seek to end **once right after opening** (you can still `seekp` backward later!) |
| `std::ios::binary` | Open in **binary mode** (disable `\n` ↔ `\r\n` newline translation on Windows) |

### Key difference: `std::ios::app` vs. `std::ios::ate`

```
  std::ios::app  ──► seek to EOF before EVERY write (strictly append-only)
  std::ios::ate  ──► seek to EOF ONCE on open (can seekp(0) afterward and overwrite)
```

---

## Part 4: Reading and writing text files

### Example (course `Write()` and `Read()`)

```cpp
#include <fstream>
#include <iostream>
#include <string>

void Write() {
    std::ofstream out{ "data.txt" };        // opens with std::ios::out | std::ios::trunc
    out << "Hello world\n";
    out << 10 << '\n';
    out.close();                            // optional: ~ofstream() also flushes & closes
}

void Read() {
    std::ifstream input{ "data.txt" };      // opens with std::ios::in
    if (!input.is_open()) {
        std::cout << "Could not open the file\n";
        return;
    }
    std::string message;
    std::getline(input, message);           // reads full line including spaces ("Hello world")

    int value{};
    input >> value;                         // reads formatted integer (10)

    std::cout << message << ':' << value << '\n';
    // input closes automatically when leaving scope (RAII)
}
```

### Constructor vs. `.open()`
You can open a file immediately in the constructor (preferred RAII style) **or** default-construct the stream and call `.open()` later — useful when reusing one stream object across multiple files (call `.close()` and `.clear()` between files):

```cpp
std::ifstream input;
input.open("data.txt");
// ...
input.close();
```

### Why `std::getline` instead of `>>` for strings?
`input >> message` stops at the **first whitespace character** — for `"Hello world"`, `input >> message` would only read `"Hello"`, leaving `"world"` in the stream so the subsequent `input >> value;` fails! `std::getline(input, message)` reads all characters up to `'\n'` (and consumes/discards the `'\n'`).

<details><summary><b>Real scenario: writing polymorphic logging to console, file, or string</b></summary>

Write diagnostic dump functions against `std::ostream&` (e.g., `void dump_ecu_state(std::ostream& os, const EcuState& s);`). In production you pass an `std::ofstream` log file; during debugging you pass `std::cout`; in unit tests you pass `std::ostringstream` and assert on the resulting string — zero code duplication.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Using `input >> str` when the text contains spaces | Use `std::getline(input, str)` to read a full line |
| Mixing `input >> value` followed immediately by `std::getline(input, line)` | `>>` leaves the trailing `'\n'` in the stream, so `getline` reads an empty line — consume it with `input >> std::ws` or `input.ignore(...)` |
| Using `std::endl` on every line inside a big file-writing loop | Use `'\n'` instead — `std::endl` flushes the OS buffer every single line and kills throughput |
| Reusing a stream with `.close()` then `.open()` without calling `.clear()` | Before C++11 (and if you inspect flags carefully), call `stream.clear()` after closing; in C++11+, successful `.open()` clears flags automatically |
| Copying an `std::ifstream` or `std::ofstream` by value | File streams are **non-copyable** (deleted copy ctor/assignment); pass by reference (`std::ostream&`) or transfer ownership with `std::move` |

---

## Summary

- `<fstream>` provides `std::ofstream` (write), `std::ifstream` (read), and `std::fstream` (both).
- All streams inherit from `ios_base` → `basic_ios` → `istream`/`ostream`, so `std::ostream&` / `std::istream&` work uniformly with console, strings, and files.
- Combine open modes with `|` (`in`, `out`, `trunc`, `app`, `ate`, `binary`).
- File streams use RAII (destructors flush and close automatically) and are movable but non-copyable.

---

## Check yourself

<details><summary>1. What happens if you open an existing non-empty file with <code>std::ofstream out{"data.txt"};</code>?</summary>

Its existing contents are **erased (truncated)** immediately, because `ofstream` defaults to `std::ios::out` (which implies `std::ios::trunc` when `in` and `app` are not specified). Use `std::ios::app` to preserve existing contents.

</details>

<details><summary>2. What is the difference between <code>std::ios::app</code> and <code>std::ios::ate</code>?</summary>

`app` forces **every** write to happen at the current end of the file (even if you try to seek earlier). `ate` seeks to the end **once** right after opening, allowing you to seek elsewhere afterward.

</details>

<details><summary>3. Why does <code>std::fstream</code> inherit virtually from <code>std::ios</code>?</summary>

Because `std::fstream` inherits from `std::iostream`, which inherits from both `std::istream` and `std::ostream`. Without `virtual` inheritance of `std::ios`, `std::fstream` would have two conflicting copies of the stream state flags and buffer pointer (the diamond problem).

</details>

---

## Interview questions

<details><summary>Why can't you pass <code>std::ofstream</code> by value to a function?</summary>

Stream classes manage an exclusive OS file handle and internal buffer, so their copy constructor and copy assignment operator are `= delete`. Pass streams by reference (`std::ostream&` or `std::ofstream&`) or transfer ownership via `std::move` (C++11).

</details>

<details><summary>Why is <code>'\n'</code> usually preferred over <code>std::endl</code> when writing files?</summary>

`std::endl` inserts a newline **and** flushes the stream buffer (`flush()`), forcing a costly OS write syscall on every line. Writing `'\n'` lets `std::filebuf` batch writes in RAM and flush efficiently in large chunks.

</details>

<details><summary>Is calling <code>file.close()</code> manually ever useful if the destructor already closes the file?</summary>

Yes, in two cases: (1) you want to release the file handle **before** the scope ends (e.g., so another process or `ifstream` can open it right away), or (2) you want to **check whether the final flush/close succeeded** (`out.close(); if (!out) { /* disk full! */ }`), since a destructor cannot throw on flush failure.

</details>

<details><summary>How does writing a function against <code>std::istream&amp;</code> / <code>std::ostream&amp;</code> improve testability?</summary>

Because `std::ifstream`/`std::ofstream`, `std::cin`/`std::cout`, and `std::istringstream`/`std::ostringstream` all inherit from `std::istream`/`std::ostream`, production code can pass file streams while unit tests pass in-memory `std::stringstream` objects with zero disk I/O.

</details>

---

## Related
- [Stream Error Handling & File Copy Utility](04-Stream-Error-Handling-and-File-Copy.md)
- [Character I/O, Seeking & fstream](05-Character-IO-Seeking-and-fstream.md)
- [String Streams](../08-More-Cpp-Goodies/03-String-Streams.md)
- [Multiple & Diamond Inheritance](../09-Object-Oriented-Programming/11-Multiple-and-Diamond-Inheritance.md)
- [Global Overloads, Stream Operators & friend](../06-Operator-Overloading/03-Global-Overloads-Stream-Operators-and-friend.md)
