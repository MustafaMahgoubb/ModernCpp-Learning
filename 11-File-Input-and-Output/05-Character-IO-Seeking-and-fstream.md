---
tags: [cpp, cpp/file-io, cpp/streams]
aliases: [put and get, seekg, seekp, tellg, tellp, fstream read write]
course: "11 - File Input & Output"
videos: "6. File IO - Part IV (Character IO & Seeking)"
---

# Character I/O, Seeking & `fstream`

> [!TIP]
> **TL;DR**: Use `put(ch)` and `get(ch)` for unformatted character-by-character I/O (preserving all whitespace). Every file stream maintains an internal position indicator — queried with **`tellg()`** (get/read) and **`tellp()`** (put/write) and moved with **`seekg()`** and **`seekp()`** relative to `ios::beg`, `ios::cur`, or `ios::end`. When using bidirectional **`std::fstream`**, remember two gotchas: it **does not create** a missing file by default, and you **must seek** when switching between writing and reading.

| Operation | Input (`ifstream` / `fstream`) | Output (`ofstream` / `fstream`) |
|---|---|---|
| Single character I/O | `in.get(ch)` | `out.put(ch)` |
| Get current byte offset | `in.tellg()` (`-1` on failure) | `out.tellp()` (`-1` on failure) |
| Move to absolute offset | `in.seekg(pos)` | `out.seekp(pos)` |
| Move by relative offset | `in.seekg(off, dir)` | `out.seekp(off, dir)` |

**Contents**
1. The problem: unformatted character I/O and random access inside files
2. Character I/O with `put()` and `get()`
3. Get/put pointers: `tellg`/`tellp` and `seekg`/`seekp`
4. Bidirectional I/O with `std::fstream` (and its two classic traps)

---

## Part 1: The problem — sequential formatted I/O isn't always enough

Formatted extraction (`>>`) skips whitespace, and sequential reading always starts at byte `0`. Often you need to:
- Read or write **every single character** faithfully (including spaces, tabs, and newlines),
- Jump directly to a specific offset (e.g., reading a header at byte 0, then jumping to a footer 16 bytes before EOF), or
- Both **write and read** the same file through one `std::fstream` object.

---

## Part 2: Character I/O with `put()` and `get()`

### What it is
- `out.put(char ch)` writes one raw character without formatting.
- `in.get(char& ch)` reads the next character (including spaces and `'\n'`) into `ch` and returns `in`, so `while (in.get(ch))` loops cleanly until EOF.

### Example (course `Write()` and `Read()`)

```cpp
#include <fstream>
#include <iostream>
#include <string>

void Write() {
    std::ofstream out{ "test.txt" };
    if (!out) {
        std::cout << "Could not open file for writing\n";
        return;
    }
    std::string message{ "C++ was invented by Bjarne" };
    for (char ch : message) {
        out.put(ch);
    }
    // Overwrite byte at index 5 with '#'
    out.seekp(5);
    out.put('#');
}

void Read() {
    std::ifstream input{ "test.txt" };
    if (!input) {
        std::cout << "Source file not found\n";
        return;
    }
    char ch{};
    while (input.get(ch)) {
        std::cout << ch;
    }
    std::cout << '\n';
}
```

Output:
```text
C++ w#s invented by Bjarne
```

---

## Part 3: Get/put pointers — `tellg`, `tellp`, `seekg`, `seekp`

### How stream positioning works

Conceptually, input streams track a **get pointer** (`g`) and output streams track a **put pointer** (`p`), representing the byte offset where the next read or write occurs:

```
  File bytes:  [C][+][+][ ][w][a][s][ ][i][n][v][e][n][t][e][d][ ][b][y][ ][B][j][a][r][n][e]
  Index:        0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25
                ▲              ▲                                               ▲           ▲
                │              │                                               │           │
             ios::beg       seekg(5)                                      seekg(-5,     ios::end
            (offset 0)     tellg()==5                                      ios::end)    (offset 26)
                                                                          tellg()==21
```

### The two overloads of `seekg` / `seekp`

1. **Absolute position:** `input.seekg(5);` — jumps to byte offset `5` from the start of the file.
2. **Relative offset + base direction:** `input.seekg(offset, direction);` where `direction` is one of:
   - `std::ios::beg` — offset forward from beginning of file (`offset >= 0`)
   - `std::ios::cur` — offset forward (`+`) or backward (`-`) from current position
   - `std::ios::end` — offset backward (`-`) from end of file (seeking `+5` past `ios::end` puts you past EOF!)

### Example

```cpp
std::ifstream input{ "test.txt" };
std::cout << "Start pos: " << input.tellg() << '\n';   // 0

input.seekg(10, std::ios::beg);
std::cout << "After seekg(10, beg): " << input.tellg() << '\n'; // 10

input.seekg(-5, std::ios::end);
std::cout << "After seekg(-5, end): " << input.tellg() << '\n'; // 21 (prints "jarne")
```

> [!NOTE]
> **Text-mode seeking caveat (Windows):** In text mode on Windows, `"\r\n"` on disk is translated to `"\n"` in memory, so byte offsets returned by `tellg()` do not always equal the count of characters read! For reliable arbitrary byte arithmetic with `seekg`/`seekp`, open the file with **`std::ios::binary`**. (In text mode, the standard only guarantees seeking to `0` or to a `std::streampos` previously returned by `tellg()`.)

---

## Part 4: Bidirectional I/O with `std::fstream`

`std::fstream` supports both reading and writing on the same file, defaulting to `std::ios::in | std::ios::out`. It has **two classic traps** that trip up almost everyone:

### Trap 1: `fstream` will NOT create a non-existent file
Because its default mode includes `std::ios::in`, opening a file that doesn't exist yet **fails** (`failbit` is set)! You must create it first (e.g., with `std::ofstream`) and then open it with `std::fstream`:

```cpp
void UsingFstream() {
    std::fstream stream{ "file.txt" };
    if (!stream) {
        std::cout << "File does not exist. Creating one...\n";
        std::ofstream out{ "file.txt" };    // creates empty file
        out.close();
        stream.open("file.txt");            // C++11+: open() clears failbit on success
    }

    stream << "Hello world\n";

    // Trap 2: BOTH get & put position are now at the END of the file!
    // Must seek back to start before reading:
    stream.seekg(0);

    std::string line;
    std::getline(stream, line);
    std::cout << line << '\n';              // prints: Hello world
}
```

### Trap 2: Shared file position + switching between read and write
In `std::fstream` (unlike `std::stringstream`!), `std::filebuf` maintains **one shared OS file offset** for both get and put:

```
  1. stream << "Hello world\n";   ──► file position moves to byte 12 (EOF!)
  2. std::getline(stream, line);  ──► ❌ reads NOTHING (already at EOF!)
  3. stream.seekg(0);             ──► rewinds file position to byte 0 ✅
  4. std::getline(stream, line);  ──► ✅ reads "Hello world"
```

Even more importantly, the C++ standard (matching C's `stdio` rule) makes switching directly from writing to reading (or reading to writing) **without an intervening seek (`seekg`/`seekp`) or flush** undefined behavior! Always call `seekg`/`seekp` when changing direction on an `fstream`.

<details><summary><b>Real scenario: fixed-size circular log / EEPROM emulation file</b></summary>

A host-side ECU simulator models a 4 KiB EEPROM in a binary file opened with `std::fstream("eeprom.bin", std::ios::in | std::ios::out | std::ios::binary)`. Reading parameter block #3 calls `seekg(3 * 64)` + `read(...)`; updating calibration byte 12 calls `seekp(12)` + `put(newVal)`. Because the file is opened in binary mode and every direction switch performs a seek, random updates work cleanly without rewriting the whole file.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Expecting `std::fstream{"new.txt"}` to create a missing file | Create it first with `std::ofstream` (or open with `ios::in \| ios::out \| ios::trunc` if overwriting is OK) |
| Writing to `std::fstream` then immediately calling `getline` / `>>` | Call `stream.seekg(0)` (or seek to the desired offset) before switching between writing and reading |
| Seeking to `seekg(5, std::ios::end)` with a **positive** offset | Use a **negative** offset (`seekg(-5, std::ios::end)`) to move backward from EOF |
| Doing byte-offset math with `seekg` on a Windows text file containing `\r\n` | Open with `std::ios::binary` whenever doing exact byte-offset seeking |
| Calling `seekg(0)` after a failed read without calling `clear()` | Call `stream.clear()` first if `failbit` was set |

---

## Summary

- `put(ch)` and `get(ch)` perform unformatted single-character I/O (including whitespace).
- `tellg()` / `seekg()` query and move the input position; `tellp()` / `seekp()` query and move the output position, relative to `ios::beg`, `ios::cur`, or `ios::end`.
- `std::fstream` does **not** create a missing file by default, shares one underlying file offset, and requires a seek when switching between writing and reading.

---

## Check yourself

<details><summary>1. Why did the first <code>std::getline(stream, line)</code> in <code>UsingFstream()</code> print nothing right after <code>stream &lt;&lt; "Hello world\n";</code>?</summary>

Because `std::filebuf` maintains one shared file position: after writing `"Hello world\n"`, the position is at the **end** of the file. Calling `stream.seekg(0)` rewinds to byte 0 so `getline` can read it (and satisfies the rule requiring a seek when switching from write to read).

</details>

<details><summary>2. What does <code>input.tellg()</code> return if the stream is in a failed state?</summary>

`-1` (specifically `std::streampos(-1)`).

</details>

<details><summary>3. How do you find the total size in bytes of an open binary <code>std::ifstream</code> using <code>seekg</code> and <code>tellg</code>?</summary>

Seek to the end (`in.seekg(0, std::ios::end)`), call `auto size = in.tellg();`, then seek back to the start (`in.seekg(0, std::ios::beg)`). (In C++17, `std::filesystem::file_size(path)` is even cleaner and avoids opening the file!)

</details>

---

## Interview questions

<details><summary>Why does <code>std::fstream{"newfile.txt"}</code> fail if <code>newfile.txt</code> does not exist, while <code>std::ofstream{"newfile.txt"}</code> succeeds?</summary>

`std::ofstream` opens with `std::ios::out` (equivalent to C `"w"`), which creates the file if missing and truncates it if present. `std::fstream` defaults to `std::ios::in | std::ios::out` (equivalent to C `"r+"`), which requires the file to already exist so it doesn't silently wipe an existing file.

</details>

<details><summary>What is the rule when switching between reading and writing on a single <code>std::fstream</code>?</summary>

You must perform a positioning call (`seekg`/`seekp`) — or `flush()` when going write→read on some platforms, though a seek works in both directions — between output and input operations. Switching directly without seeking is undefined behavior because of internal `filebuf` buffering.

</details>

<details><summary>Why is byte-offset arithmetic with <code>seekg</code> unreliable in text mode on Windows?</summary>

In text mode on Windows, `\r\n` (2 bytes on disk) is translated to `\n` (1 byte in memory), so adding `N` characters to a position doesn't match `N` bytes on disk. Always open in `std::ios::binary` when doing random byte-offset seeking.

</details>

<details><summary>What is the difference between <code>in &gt;&gt; ch</code> and <code>in.get(ch)</code>?</summary>

`in >> ch` is formatted input: it **skips leading whitespace** (spaces, tabs, newlines) before reading a character. `in.get(ch)` is unformatted input: it reads the very next character verbatim, including whitespace.

</details>

---

## Related
- [File I/O Basics & Stream Hierarchy](03-File-IO-Basics-and-Stream-Hierarchy.md)
- [Stream Error Handling & File Copy Utility](04-Stream-Error-Handling-and-File-Copy.md)
- [Binary File I/O](06-Binary-File-IO.md)
- [Filesystem Library Basics](02-Filesystem-Library-Basics.md)
