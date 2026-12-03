---
tags: [cpp, cpp/file-io, cpp/streams]
aliases: [Stream state flags, goodbit, failbit, badbit, eofbit, File copy utility]
course: "11 - File Input & Output"
videos: "4. File IO - Part II (Error Handling); 5. File IO - Part III (Copy Utility)"
---

# Stream Error Handling & File Copy Utility

> [!TIP]
> **TL;DR**: Every C++ stream tracks an internal 4-state bitmask (`goodbit`, `eofbit`, `failbit`, `badbit`). Once `failbit` or `badbit` is set, **all further I/O operations silently do nothing** until you call `.clear()`. Never loop with `while (!stream.eof())` — `eofbit` is only set *after* a read tries to read past the end. Instead, always test the read operation itself: **`while (std::getline(input, line))`**.

| Bitmask flag | Query function | Meaning |
|---|---|---|
| `std::ios::goodbit` (`0`) | `good()` | No error flags set — all bits are 0 |
| `std::ios::eofbit` | `eof()` | Previous read hit end-of-file |
| `std::ios::failbit` | `fail()` / `!s` | Logical I/O failure (file not opened, wrong format, or read failed at EOF) |
| `std::ios::badbit` | `bad()` | Unrecoverable low-level I/O error (disk/hardware failure, corrupted stream buffer) |

**Contents**
1. The problem: silent stream failures
2. Stream state flags (`good`, `eof`, `fail`, `bad`) and `clear()` / `setstate()`
3. Why `while (!stream.eof())` is broken
4. Worked example: text File Copy Utility

---

## Part 1: The problem — silent failures in C++ streams

By default, C++ streams do **not** throw exceptions when a file cannot be opened or when reading fails. Instead, they quietly set an internal error flag and turn every subsequent `>>`, `<<`, or `getline` into a silent no-op:

```cpp
std::ifstream input{ "does_not_exist.txt" }; // no crash, no exception!
int value = 999;
input >> value;                              // silently does NOTHING!
```

Without checking stream state, your program happily continues processing garbage or uninitialized variables.

---

## Part 2: Stream state flags, `clear()`, and `setstate()`

### How the state bitmask works in memory

Inside `std::basic_ios`, the stream stores an integer bitmask (`iostate`):

```
  iostate bitmask (conceptual bits)
  ┌────────┬─────────┬────────┐
  │ badbit │ failbit │ eofbit │   goodbit == 0 (ALL three bits are 0)
  └────────┴─────────┴────────┘
       │         │        │
       ▼         ▼        ▼
     bad()     fail()   eof()
             (also true if badbit is set!)

  bool(stream)  ===  !stream.fail()   (true iff BOTH failbit and badbit are 0)
  !stream       ===   stream.fail()   (true iff EITHER failbit or badbit is 1)
```

Notice two subtle rules:
- `fail()` returns `true` when **either `failbit` OR `badbit`** is set!
- `good()` returns `true` only when **all three** (`eofbit`, `failbit`, `badbit`) are 0. A read can succeed and set `eofbit` simultaneously (e.g., reading the last integer at the very end of a file without a trailing newline): then `bool(stream)` is `true`, `eof()` is `true`, and `good()` is `false`!

### Example (course `Read()` tracing flags)

```cpp
#include <fstream>
#include <iostream>
#include <string>

void Read() {
    std::ifstream input{ "data.txt" };
    if (!input) {                                // same as input.fail()
        std::cout << "Could not open the file\n";
        return;
    }

    std::string message;
    std::getline(input, message);                // succeeds ("Hello world")
    int value{};
    input >> value;                              // succeeds (10)
    input >> value;                              // tries to read PAST end of file!

    if (input.eof())  std::cout << "End of file encountered\n";
    if (input.good()) std::cout << "I/O operations are successful\n";
    else              std::cout << "Some I/O operations failed\n";

    // Manual state manipulation:
    input.setstate(std::ios::failbit);           // ORs failbit into current state
    input.clear();                               // resets state to goodbit (clears ALL flags!)
}
```

### Step-by-step state trace (`data.txt` contains `"Hello world\n10\n"`)

| Step | Operation | `good()` | `eof()` | `fail()` | `bad()` |
|---|---|---|---|---|---|
| 1 | Open `"data.txt"` | `true` | `false` | `false` | `false` |
| 2 | `std::getline(input, message)` | `true` | `false` | `false` | `false` |
| 3 | 1st `input >> value` (reads `10`) | `true` | `false` | `false` | `false` |
| 4 | 2nd `input >> value` (hits EOF, no int) | `false` | **`true`** | **`true`** | `false` |
| 5 | `input.clear()` | **`true`** | `false` | `false` | `false` |

> [!TIP]
> **`is_open()` vs. `fail()` / `!input`:**
> `is_open()` specifically checks whether the stream is associated with an open OS file handle. `!input` (or `input.fail()`) checks whether opening *or any subsequent I/O* failed. Right after construction, `if (!input)` is the most concise and idiomatic check.

---

## Part 3: Why `while (!stream.eof())` is broken

In Video 5, the copy loop is written as:

```cpp
// ❌ BUGGY IDIOM shown in course video:
std::string line;
while (!std::getline(input, line).eof()) {
    output << line << '\n';
}
```

> [!NOTE]
> **Course correction:** `while (!std::getline(input, line).eof())` has **two real bugs**:
> 1. **Drops the last line** if the source file does not end with a trailing `\n`! On that final line, `std::getline` reads the text into `line` **and** hits EOF in the same call — setting `eofbit` immediately, so `!eof()` becomes `false` and the last line is never written to `output`!
> 2. **Infinite loop on I/O error:** If a disk error sets `badbit` (without `eofbit`), `eof()` stays `false` forever!
>
> **Always use the idiomatic C++ loop:**
> ```cpp
> while (std::getline(input, line)) {
>     output << line << '\n';
> }
> ```
> Why this works: `std::getline` returns `input`, which converts to `bool` via `operator bool()` (`!fail()`). When the final line (with or without `\n`) is read, `failbit` is still `0` → `true` (line is written!). On the *next* iteration, `getline` extracts 0 characters → sets `eofbit` AND `failbit` → `false` (loop exits cleanly!).

---

## Part 4: Worked example — Text File Copy Utility

Combining `<filesystem>` (`current_path()`, `/=`) with `<fstream>` and the fixed `getline` loop:

```cpp
#include <filesystem>
#include <fstream>
#include <iostream>
#include <string>

namespace fs = std::filesystem;

int main() {
    fs::path source = fs::current_path() / "Source.cpp";
    fs::path dest   = fs::current_path() / "Copy.cpp";

    std::ifstream input{ source };
    if (!input) {
        std::cerr << "Source file not found: " << source.string() << '\n';
        return 1;
    }

    std::ofstream output{ dest };
    if (!output) {
        std::cerr << "Could not open destination: " << dest.string() << '\n';
        return 1;
    }

    std::string line;
    while (std::getline(input, line)) {
        output << line << '\n';
    }

    if (input.bad() || !output) {
        std::cerr << "I/O error occurred during copy\n";
        return 1;
    }
    return 0;
}
```

Note that this line-by-line utility is for **text files only**: it splits on `'\n'` and rewrites newlines (and adds a trailing newline if missing). For arbitrary binary files (images, firmware `.bin`, executables), use binary mode and byte buffers (see [Binary File I/O](06-Binary-File-IO.md)) or C++17's `std::filesystem::copy_file(source, dest)`.

<details><summary><b>Extra: enabling exceptions on C++ streams</b></summary>

If you want a stream to throw `std::ios_base::failure` automatically instead of checking flags manually, call `.exceptions(...)`:

```cpp
std::ifstream input;
input.exceptions(std::ios::failbit | std::ios::badbit);
input.open("missing.txt"); // throws std::ios_base::failure!
```

Be cautious with `failbit` in `.exceptions(...)`: normal EOF at the end of a `getline` loop also sets `failbit` and will throw! Most codebases prefer checking `if (!stream)` explicitly or enabling only `std::ios::badbit`.

</details>

<details><summary><b>Real scenario: parsing a corrupted config file on an embedded Linux gateway</b></summary>

A startup daemon reads sensor calibration floats from `calibration.cfg`. If a power cut left a half-written line (`"gain=Na"`), `cfg >> gain` sets `failbit` without crashing. Checking `if (!cfg)` lets the daemon log the exact bad line, call `cfg.clear()`, skip the rest of the line with `cfg.ignore(...)`, and fall back to factory defaults rather than booting with zeroed gains.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Looping with `while (!input.eof())` or `while (!std::getline(input, line).eof())` | Always test the extraction directly: `while (std::getline(input, line))` or `while (input >> x)` |
| Forgetting to check if `std::ofstream` opened successfully | Check `if (!output)` just like `if (!input)` — directories may not exist or lack write permission |
| Trying to keep reading or seeking after `eofbit`/`failbit` is set | Call `stream.clear()` first to reset error flags back to `goodbit` |
| Confusing `clear()` (resets stream **state flags**) with erasing file contents | `stream.clear()` only clears error bits — it never clears the file or string buffer |
| Copying binary files with `std::getline` | Open with `std::ios::binary` and use `read()`/`write()` (or `std::filesystem::copy_file`) |

---

## Summary

- Streams track 4 states: `goodbit` (0), `eofbit`, `failbit`, and `badbit`.
- `if (!stream)` checks `fail()` (which is true for `failbit` or `badbit`); `clear()` resets all flags to `goodbit`; `setstate(flag)` ORs a flag in.
- Never loop on `!stream.eof()` — test the read expression itself (`while (std::getline(input, line))`).
- Text copy with `getline` works only for text files; use binary I/O or `fs::copy_file` for binary files.

---

## Check yourself

<details><summary>1. Suppose <code>file.txt</code> contains <code>"Line1\nLine2"</code> with NO trailing newline. What happens with <code>while (!std::getline(in, line).eof())</code> vs. <code>while (std::getline(in, line))</code>?</summary>

With `!getline(...).eof()`, reading `"Line2"` hits EOF on the same call, so `eof()` is `true` and `"Line2"` is **skipped/dropped**. With `while (std::getline(in, line))`, `failbit` is still `false` after reading `"Line2"`, so `"Line2"` is processed and the loop exits cleanly on the next iteration.

</details>

<details><summary>2. What does <code>input.clear();</code> do on an <code>std::ifstream</code>?</summary>

It resets the stream's internal error state bitmask (`iostate`) back to `std::ios::goodbit` (clearing `eofbit`, `failbit`, and `badbit`). It does **not** erase the file's contents.

</details>

<details><summary>3. After a stream hits EOF during a read, <code>input.seekg(0);</code> appears to fail. Why?</summary>

If `failbit` was set when the previous read failed at EOF, `seekg` is a no-op until you call `input.clear()` first! (In C++11+, `seekg` clears `eofbit`, but it will NOT clear `failbit`.)

</details>

---

## Interview questions

<details><summary>What is the difference between <code>failbit</code> and <code>badbit</code> in C++ streams?</summary>

`failbit` indicates a recoverable logical/format error — such as failing to open a file, reading `"abc"` into an `int`, or reaching EOF with nothing left to extract. `badbit` indicates a serious, usually unrecoverable low-level I/O failure such as a disk read error or corrupted stream buffer. `fail()` returns `true` if either `failbit` or `badbit` is set; `bad()` checks only `badbit`.

</details>

<details><summary>Why is <code>while (!in.eof())</code> considered an anti-pattern in C++?</summary>

Because `eofbit` is not a look-ahead flag — it is set only *after* a read operation actually attempts to read past the end of the file. Testing `!in.eof()` before reading causes an extra iteration with stale/failed data (or drops the last line if tested after `getline` when there's no trailing newline), and loops infinitely if a non-EOF read failure (`failbit`/`badbit`) occurs.

</details>

<details><summary>How does <code>if (input)</code> work syntactically on a stream object?</summary>

`std::basic_ios` provides an `explicit operator bool() const` (since C++11) that returns `!fail()`, plus `bool operator!() const` returning `fail()`. Because `operator bool` is `explicit`, a stream can be used in `if`/`while` conditions without accidentally converting to an integer in arithmetic expressions.

</details>

<details><summary>How do you recover from a failed formatted read (e.g., user typed letters when an <code>int</code> was expected)?</summary>

First call `stream.clear()` to clear `failbit`, then discard the offending characters from the buffer with `stream.ignore(std::numeric_limits<std::streamsize>::max(), '\n')` before attempting the next read.

</details>

---

## Related
- [Filesystem Library Basics](02-Filesystem-Library-Basics.md)
- [File I/O Basics & Stream Hierarchy](03-File-IO-Basics-and-Stream-Hierarchy.md)
- [Character I/O, Seeking & fstream](05-Character-IO-Seeking-and-fstream.md)
- [Binary File I/O](06-Binary-File-IO.md)
