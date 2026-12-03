---
tags: [cpp, cpp/file-io, moc]
aliases: [Section 11, File Input and Output, File IO]
course: "11 - File Input & Output"
---

# 11 · File Input & Output

Writing clean paths with C++11 raw string literals, navigating files and directories portably with C++17 `<filesystem>`, understanding the `<fstream>` stream hierarchy and error flags, seeking with get/put pointers, and transferring raw bytes safely with binary file I/O.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [Raw String Literals (C++11)](01-Raw-String-Literals.md) | `R"(...)"`, custom delimiters `R"MSG(...)MSG"`, zero runtime overhead |
| 02 | [Filesystem Library Basics (C++17)](02-Filesystem-Library-Basics.md) | `std::filesystem::path`, `current_path()`, `/=`, `directory_iterator` |
| 03 | [File I/O Basics & Stream Hierarchy](03-File-IO-Basics-and-Stream-Hierarchy.md) | `ios_base` → `ifstream`/`ofstream`/`fstream`, open modes, RAII buffering |
| 04 | [Stream Error Handling & File Copy Utility](04-Stream-Error-Handling-and-File-Copy.md) | `good`/`eof`/`fail`/`bad`, `clear()`, why `while (getline(...))` beats `!eof()` |
| 05 | [Character I/O, Seeking & `fstream`](05-Character-IO-Seeking-and-fstream.md) | `put`/`get`, `tellg`/`seekg`/`tellp`/`seekp`, bidirectional `fstream` traps |
| 06 | [Binary File I/O](06-Binary-File-IO.md) | `std::ios::binary`, `write`/`read`, little-endian layout, struct padding & portability |

**Suggested order:** 01 → 02 → 03 → 04 → 05 → 06. Notes 03 and 04 are the core for all stream work.

## Course videos → notes

<details><summary>Which video is covered where</summary>

| Video | Note(s) |
|---|---|
| 1. Raw String Literals (C++11) | 01 |
| 2. Introduction to Filesystem Library (C++17) (DEPRECATED) | 02 |
| 3. File IO - Part I (Basics) | 03 |
| 4. File IO - Part II (Error Handling) | 04 |
| 5. File IO - Part III (Copy Utility) | 02, 04 |
| 6. File IO - Part IV (Character IO & Seeking) | 05 |
| 7. File IO - Part V (Binary IO) | 06 |

</details>

## Section concept map

```
  Paths & Directories
    ├── Raw string literals R"(...)" / R"DELIM(...)DELIM"
    └── std::filesystem (path, current_path, /=, directory_iterator)

  <fstream> Stream Hierarchy
    ├── std::ofstream  ──► text write (<<, put)   / binary write (write)
    ├── std::ifstream  ──► text read  (>>, getline, get) / binary read (read)
    └── std::fstream   ──► read + write (must exist; seek when switching direction)

  State & Positioning
    ├── Flags: goodbit, eofbit, failbit, badbit  (clear(), setstate())
    └── Offsets: tellg/seekg, tellp/seekp  (ios::beg, ios::cur, ios::end)
```

## Quick revision

<details><summary>The whole section on one screen</summary>

- **`R"(...)"`** disables escape sequences at compile time; use `R"MSG(...)MSG"` (≤16 chars) when text contains `)"`.
- **`#include <filesystem>`** (`std::filesystem`) replaces `<experimental/filesystem>`. `path` is lexical only (never checks disk); join segments with `/` or `/=`.
- **`ofstream`** (write, creates/truncates), **`ifstream`** (read), **`fstream`** (read+write, doesn't create missing files). All close automatically via RAII.
- **`std::ios::app`** seeks to EOF before *every* write; **`std::ios::ate`** seeks to EOF *once* on open.
- Never loop on `!stream.eof()` — always write **`while (std::getline(in, line))`** or `while (in >> x)`. Call `clear()` to reset error flags.
- **`tellg`/`seekg`** (read) and **`tellp`/`seekp`** (write) move stream positions; **`fstream`** requires a seek when switching between write and read.
- Binary I/O needs **`std::ios::binary`** + `write(reinterpret_cast<const char*>(&x), sizeof(x))` / `read(reinterpret_cast<char*>(&x), sizeof(x))`.
- Little-endian puts the **least significant byte** at the lowest address (`12345678` → `4E 61 BC 00`). Never bulk-write structs with pointers, `std::string`, or vtables.

</details>
