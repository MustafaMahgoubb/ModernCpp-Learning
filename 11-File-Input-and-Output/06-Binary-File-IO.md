---
tags: [cpp, cpp/file-io, cpp/binary, cpp/memory]
aliases: [Binary file I/O, std::ios::binary, stream write and read, Little endian, Struct serialization]
course: "11 - File Input & Output"
videos: "7. File IO - Part V (Binary IO)"
---

# Binary File I/O

> [!TIP]
> **TL;DR**: Text files store human-readable ASCII characters (`12345678` takes **8 bytes**); binary files store raw in-memory bytes (`int` `12345678` takes **4 bytes**: `4E 61 BC 00` on little-endian x86/x64). Always open binary streams with **`std::ios::binary`** and use **`write(reinterpret_cast<const char*>(&obj), sizeof(obj))`** and **`read(reinterpret_cast<char*>(&obj), sizeof(obj))`**. Dumping raw structs directly works **only** for trivially copyable structs with no pointers/`std::string`, and includes compiler padding bytes — for portable wire/file formats, serialize fields explicitly.

| Aspect | Text file (`<<` / `>>`) | Binary file (`write` / `read` + `ios::binary`) |
|---|---|---|
| Representation of `int{12345678}` | 8 ASCII bytes: `31 32 33 34 35 36 37 38` | 4 raw bytes (little-endian): `4E 61 BC 00` |
| Newline translation on Windows | `\n` ↔ `\r\n` | **None** (exact byte-for-byte fidelity) |
| Human-readable in Notepad? | Yes | No (use a hex viewer) |
| Compactness & speed | Slower (formatting/parsing), larger | Faster (no parsing), fixed compact size |

**Contents**
1. The problem: text formatting wastes space and corrupts raw bytes
2. Writing and reading primitives in binary mode (and endianness)
3. Writing and reading structs (`Record`) and struct padding in memory
4. Storing multiple records & portability pitfalls

---

## Part 1: The problem — why text mode breaks raw binary data

Suppose you write the integer `12345678` into a text file vs. a binary file:
- In text mode (`textstream << 12345678`), C++ converts the integer into 8 ASCII characters (`'1'`, `'2'`, …, `'8'` = **8 bytes**). Reading it back requires parsing ASCII back to binary.
- Worse, if you write raw bytes containing `0x0A` (`'\n'`) **without** `std::ios::binary` on Windows, the runtime silently injects a `0x0D` (`'\r'`) byte before every `0x0A`, **corrupting** your binary data!

Always pass **`std::ios::binary`** to both `ofstream` and `ifstream` for binary files.

---

## Part 2: Writing and reading primitives in binary mode

### What it is
- `ostream::write(const char* buf, std::streamsize count)` writes `count` raw bytes starting at `buf`.
- `istream::read(char* buf, std::streamsize count)` reads `count` raw bytes into `buf`.
- Because `char` represents 1 byte in C++, cast the object's address with `reinterpret_cast<const char*>` (for `write`) or `reinterpret_cast<char*>` (for `read`).

### Example (course `12345678` demo)

```cpp
#include <fstream>
#include <iostream>

int main() {
    int num{ 12345678 };   // 0x00BC614E in hexadecimal

    // Write 4 raw bytes
    {
        std::ofstream binstream{ "binary.bin", std::ios::binary | std::ios::out };
        binstream.write(reinterpret_cast<const char*>(&num), sizeof(num));
    } // RAII closes & flushes binstream before reading

    // Read 4 raw bytes back
    num = 0;
    {
        std::ifstream input{ "binary.bin", std::ios::binary | std::ios::in };
        input.read(reinterpret_cast<char*>(&num), sizeof(num));
    }
    std::cout << num << '\n'; // prints: 12345678
}
```

### In memory & on disk (verified on MSVC 64-bit x86-64)

`12345678` in hexadecimal is **`0x00BC614E`** (MSB = `0x00`, LSB = `0x4E`).

```
  Text file ("data"):      31  32  33  34  35  36  37  38    (8 bytes: ASCII '1'..'8')

  Binary file ("binary"):  4E  61  BC  00                    (4 bytes: little-endian!)
  Byte offset:             +0  +1  +2  +3
                           ▲            ▲
                          LSB          MSB
```

> [!NOTE]
> **Course correction (Little-Endian definition):** In Video 7, the instructor says little-endian stores "the *most* significant byte in the smallest memory address" — that's reversed!
> - **Little-endian** (x86/x64, most ARM) stores the **LEAST significant byte (LSB)** at the lowest address (`4E` at offset `+0`, then `61`, `BC`, `00`).
> - **Big-endian** (network byte order, some automotive PowerPC/CAN protocols) stores the **MOST significant byte (MSB)** at the lowest address (`00 61...` → `00 BC 61 4E`).

---

## Part 3: Writing and reading structs (`Record`)

### Example (course `Record` struct)

```cpp
#include <cstring>
#include <fstream>
#include <iostream>

struct Record {
    int  id;
    char name[10];
};

void WriteRecord(const Record* p) {
    std::ofstream binstream{ "records.bin", std::ios::binary | std::ios::out };
    binstream.write(reinterpret_cast<const char*>(p), sizeof(Record));
}

Record GetRecord() {
    std::ifstream input{ "records.bin", std::ios::binary | std::ios::in };
    Record r{};
    input.read(reinterpret_cast<char*>(&r), sizeof(Record));
    return r;
}

int main() {
    Record r{};                       // zero-initializes padding bytes too!
    r.id = 1001;                      // 0x000003E9 -> E9 03 00 00
    std::strncpy(r.name, "Umar", sizeof(r.name) - 1);
    r.name[sizeof(r.name) - 1] = '\0';

    WriteRecord(&r);

    Record r2 = GetRecord();
    std::cout << r2.id << ':' << r2.name << '\n'; // prints: 1001:Umar
}
```

> [!NOTE]
> **Course notes:**
> 1. The video uses `strcpy_s(r.name, 10, "Umar")`, which is MSVC-specific (C11 Annex K, not available by default on GCC/Clang). Portable C++ uses `std::strncpy` with explicit null termination or `std::snprintf`.
> 2. **Struct padding in memory (verified MSVC 64-bit):** `sizeof(int) = 4` and `sizeof(name) = 10`, yet **`sizeof(Record) = 16`**, NOT 14! The compiler appends **2 bytes of tail padding** so arrays of `Record` keep every `id` 4-byte aligned:

```
  Record in memory (sizeof(Record) == 16 bytes, MSVC/GCC/Clang 64-bit)
  Offset:   0   1   2   3 │ 4   5   6   7   8   9  10  11  12  13 │ 14  15
          ┌───────────────┼───────────────────────────────────────┼────────┐
  Field:  │   id (4 B)    │           name[10] (10 B)             │  pad   │
  Bytes:  │ E9  03  00  00│'U' 'm' 'a' 'r' '\0' 00  00  00  00  00│ 00  00 │
          └───────────────┴───────────────────────────────────────┴────────┘
                                                                   ▲
                                                      Always zero-init (`Record r{}`)
                                                      so uninitialized stack junk isn't
                                                      written into padding bytes!
```

---

## Part 4: Multiple records, EOF, and portability rules

### Reading/writing multiple records
Because binary files have no newline/field delimiters, you need an explicit **framing scheme** — either:
1. **Header count:** write a fixed-width count (`std::uint32_t count`) first, then `count` records; when reading, read `count` first and loop `count` times, OR
2. **Read until EOF:** loop `while (input.read(reinterpret_cast<char*>(&r), sizeof(r))) { ... }` (and check `input.gcount()` if you want to detect truncated/partial records!).

> [!NOTE]
> **Course correction (binary files and "EOF character"):** The video remarks that "binary files do not have an end-of-file character in them." On modern OSes (Windows/Linux/macOS), **neither** text nor binary files store an EOF character on disk — the filesystem tracks the exact file size in bytes, and `read()` sets `eofbit`/`failbit` when hitting that byte count. Writing a record count header (plus a magic number and format version) is still great practice so readers can pre-allocate, validate integrity, and detect truncated files!

### When raw `write(&obj, sizeof(obj))` is **FORBIDDEN** (Undefined Behavior / Corruption)

Never dump an object directly with `write(&obj, sizeof(obj))` if it contains:
- **`std::string`, `std::vector`, raw pointers, or smart pointers:** you would write the **memory address** (`0x00007FF...`), not the string/array contents! Reading that pointer back in another run causes an immediate segfault.
- **Virtual functions:** you would serialize the **vptr** (address of the vtable), which changes on every run (ASLR).
- **Cross-machine / cross-compiler files:** struct padding, `sizeof(int)`/`sizeof(long)`, and endianness can differ across CPUs/compilers. For portable binary formats, use fixed-width types (`std::int32_t`, `std::uint16_t`), serialize field-by-field in a defined endianness, or use a serialization library (Protobuf, FlatBuffers, CBOR).

<details><summary><b>Real scenario: automotive black-box / CAN frame log format</b></summary>

An ECU data recorder logs millions of CAN frames to flash storage as binary records: a 16-byte file header (`magic[4] = "CANL"`, `uint16_t version`, `uint32_t record_count`, CRC32) followed by fixed-width fields (`uint64_t timestamp_us`, `uint32_t can_id`, `uint8_t dlc`, `uint8_t data[8]`). Each field is serialized in explicit little-endian byte order rather than dumping a raw C++ struct with `sizeof`, guaranteeing that ARM MCU firmware and an x86-64 PC analysis tool read the exact same bytes with zero padding or alignment surprises.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Omitting `std::ios::binary` when calling `write()` / `read()` | Always open binary files with `std::ios::binary` (prevents `\n` ↔ `\r\n` corruption on Windows) |
| Calling `write(&obj, sizeof(obj))` on a struct containing `std::string`, `std::vector`, or pointers | Only bulk-write **trivially copyable** value structs (`static_assert(std::is_trivially_copyable_v<T>)`); serialize dynamic data as length + bytes |
| Leaving a struct uninitialized (`Record r;`) before binary writing | Zero-initialize (`Record r{};`) so uninitialized stack bytes in `name` or tail padding aren't leaked to disk |
| Assuming `sizeof(Record)` equals the sum of member sizes | Remember compiler alignment padding (`4 + 10 = 14`, but `sizeof(Record) == 16`) |
| Ignoring `input.gcount()` after `read()` | Check `if (input.read(...))` or verify `input.gcount() == sizeof(Record)` to catch truncated files |

---

## Summary

- Always open binary files with **`std::ios::binary`** and transfer bytes with **`write(reinterpret_cast<const char*>(&x), sizeof(x))`** and **`read(reinterpret_cast<char*>(&x), sizeof(x))`**.
- Little-endian stores the **least significant byte** at the lowest address (`12345678` = `0x00BC614E` → `4E 61 BC 00`).
- Raw struct dumping works **only** for trivially copyable structs without pointers/strings/vtables, includes padding bytes (`sizeof(Record) == 16`), and is not portable across architectures.
- Store a header (magic, version, record count) or loop `while (in.read(...))` + check `gcount()` for multi-record binary files.

---

## Check yourself

<details><summary>1. Why is <code>sizeof(Record)</code> equal to 16 bytes instead of 14 bytes for <code>struct Record { int id; char name[10]; };</code>?</summary>

`int` requires 4-byte alignment, so the struct's total size must be a multiple of 4 (so that in a `Record[]` array, the next element's `id` is also 4-byte aligned). `4 + 10 = 14`, rounded up to 16 with **2 bytes of tail padding**.

</details>

<details><summary>2. What goes wrong if you replace <code>char name[10];</code> with <code>std::string name;</code> inside <code>Record</code> and still use <code>binstream.write(reinterpret_cast&lt;const char*&gt;(&amp;r), sizeof(r))</code>?</summary>

`std::string` holds internal pointers/size/capacity metadata (not necessarily the characters themselves). Writing its raw bytes dumps a raw heap pointer to disk; reading that pointer back into another `std::string` creates a dangling pointer and causes undefined behavior / crash (and double-free on destruction).

</details>

<details><summary>3. On a little-endian machine, what 4 hex bytes are written for <code>std::uint32_t x = 0x12345678;</code>?</summary>

`78 56 34 12` — least significant byte (`0x78`) at offset 0, most significant byte (`0x12`) at offset 3.

</details>

---

## Interview questions

<details><summary>What does <code>std::ios::binary</code> actually change when opening a file stream?</summary>

It disables platform-specific text translations — most notably on Windows, where text mode translates `'\n'` (0x0A) to `"\r\n"` (0x0D 0x0A) on write and back on read (and treats Ctrl-Z `0x1A` as EOF in some legacy C runtimes). Note that `std::ios::binary` does **not** change `<<`/`>>` into binary writers — you still must use `read()` and `write()` for raw byte transfers.

</details>

<details><summary>What C++ type trait can you use with <code>static_assert</code> to guard against accidentally raw-writing a non-trivial struct?</summary>

`static_assert(std::is_trivially_copyable_v<Record>);` (from `<type_traits>`). It catches `std::string`, `std::vector`, virtual functions, and custom copy constructors at compile time — though you must still watch out for raw pointers, padding, and endianness manually.

</details>

<details><summary>Why is writing a raw C++ struct to a binary file not portable across machines or compilers?</summary>

Because (1) different CPUs have different **endianness** (little vs. big), (2) built-in types like `int` or `long` can have different sizes across ABIs (e.g., `long` is 4 bytes on Windows x64 LLP64 vs. 8 bytes on Linux x64 LP64), and (3) compilers may insert different **alignment padding** bytes. Portable formats serialize fixed-width fields (`uint32_t`, etc.) explicitly in a documented byte order.

</details>

<details><summary>How do you detect a truncated (partial) read when using <code>std::ifstream::read()</code>?</summary>

`read()` sets `eofbit` and `failbit` if fewer than `count` bytes were available. Check `if (!input)` (or `if (input.gcount() != expected_bytes)`) — `gcount()` returns the exact number of bytes extracted by the last unformatted input operation.

</details>

---

## Related
- [File I/O Basics & Stream Hierarchy](03-File-IO-Basics-and-Stream-Hierarchy.md)
- [Stream Error Handling & File Copy Utility](04-Stream-Error-Handling-and-File-Copy.md)
- [Character I/O, Seeking & fstream](05-Character-IO-Seeking-and-fstream.md)
- [Type Traits & static_assert](../12-Templates/10-Type-Traits-and-static-assert.md)
- [C-Strings vs std::string](../08-More-Cpp-Goodies/02-C-Strings-vs-std-string.md)
