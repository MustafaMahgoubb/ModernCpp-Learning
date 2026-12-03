---
tags: [cpp, cpp/file-io, cpp/cpp17, cpp/filesystem]
aliases: [std::filesystem, filesystem::path, directory_iterator, current_path]
course: "11 - File Input & Output"
videos: "2. Introduction to Filesystem Library (C++17) (DEPRECATED); 5. File IO - Part III (Copy Utility — path & current_path)"
---

# Filesystem Library Basics (C++17)

> [!TIP]
> **TL;DR**: C++17's `<filesystem>` library (`std::filesystem`) provides portable, cross-platform path manipulation (`path`), path composition (`/` and `/=`), working-directory queries (`current_path()`), and directory traversal (`directory_iterator`) without hand-coding Windows `\` vs. POSIX `/` logic. Constructing a `path` is purely lexical — it **never** checks whether the file or directory actually exists on disk.

| Component | Purpose | Touches disk? |
|---|---|---|
| `std::filesystem::path` | Portable path wrapper, splitting, joining (`/`, `/=`) | No (lexical only) |
| `std::filesystem::exists(p)` | Checks whether `p` exists on the filesystem | Yes |
| `std::filesystem::current_path()` | Returns current working directory as a `path` | Yes |
| `std::filesystem::directory_iterator` | Iterates entries in a directory (non-recursive) | Yes |

**Contents**
1. The problem: platform-specific path strings and OS directory APIs
2. `std::filesystem::path` — construction, inspection, and iteration
3. Composing paths with `current_path()` and `/=`
4. Listing directories with `directory_iterator`

---

## Part 1: The problem — non-portable path strings and OS APIs

Before C++17, manipulating paths and listing directories forced you to either:
- Manually concatenate strings with `"\\"` on Windows vs. `"/"` on Linux (easy to produce broken paths like `"C:\\tempfoo.txt"` or double slashes), and
- Call OS-specific C APIs (`FindFirstFile`/`FindNextFile` on Windows vs. `opendir`/`readdir` on POSIX) wrapped in `#ifdef _WIN32`.

> [!NOTE]
> **Course update (C++17 finalized):** The video was recorded before C++17 was finalized and uses `#include <experimental/filesystem>` with `namespace fs = std::experimental::filesystem;`. Since C++17 (MSVC `/std:c++17`, GCC 8+, Clang 7+), always use **`#include <filesystem>`** and **`namespace fs = std::filesystem;`**. (Note: GCC 8 required linking `-lstdc++fs`; GCC 9+ and MSVC link it automatically.)

---

## Part 2: `std::filesystem::path` — construction, inspection, and iteration

### What it is
`std::filesystem::path` encapsulates a filesystem path in the platform's native character type (`wchar_t` on Windows, `char` on Linux/macOS) and parses it into portable components: root name (`C:`), root directory (`\`), directory names, stem, and extension.

### Example

```cpp
#include <filesystem>
#include <iostream>

namespace fs = std::filesystem;

int main() {
    fs::path p{ R"(C:\temp\newfile.txt)" };   // lexical only — file need NOT exist!

    if (p.has_filename()) {
        std::cout << "Filename:  " << p.filename()  << '\n'; // "newfile.txt"
        std::cout << "Stem:      " << p.stem()      << '\n'; // "newfile"
        std::cout << "Extension: " << p.extension() << '\n'; // ".txt"
        std::cout << "Parent:    " << p.parent_path() << '\n'; // "C:\\temp"
    }

    // Iterate over individual lexical components
    for (const auto& part : p) {
        std::cout << part << '\n';
    }
}
```

### How `path` breaks down components

```
  path p{ R"(C:\temp\newfile.txt)" }
  ┌──────┬──────┬────────┬─────────────┐
  │ "C:" │ "\\" │ "temp" │"newfile.txt"│   ◄── yielded by `for (const auto& part : p)`
  └──────┴──────┴────────┴─────────────┘
   root    root   subdir     filename
   name    dir            ┌─────┴─────┐
                         stem       extension
                       "newfile"     ".txt"
```

### Key rules
- **Does NOT check disk existence:** `fs::path p{ R"(Z:\does\not\exist.txt)" };` succeeds without error. Call `fs::exists(p)` when you actually want to query the OS.
- **Quotes on `operator<<`:** Streaming a `fs::path` directly (`std::cout << p`) prints it wrapped in quotes (using `std::quoted`) to make spaces visible; call `p.string()` if you want raw unquoted text.
- **Direct compatibility with `<fstream>` (C++17):** `std::ifstream` and `std::ofstream` accept `fs::path` directly — no `.string()` conversion needed!

---

## Part 3: Composing paths with `current_path()` and `/=`

In the course's File Copy Utility (Video 5), `source` and `dest` paths are built portably from the current working directory using `current_path()` and the overloaded `/=` (or `/`) operator:

```cpp
#include <filesystem>
#include <iostream>

namespace fs = std::filesystem;

int main() {
    fs::path source(fs::current_path());
    source /= "Source.cpp";          // automatically inserts '\' on Windows, '/' on Linux!

    fs::path dest(fs::current_path());
    dest /= "Copy.cpp";

    // Or concisely with operator/:
    fs::path backup = fs::current_path() / "backup" / "Copy.cpp";

    std::cout << source.string() << '\n';
    std::cout << dest.string()   << '\n';
}
```

> [!WARNING]
> Do not confuse `/=` (append path **with** platform separator) with `+=` (pure string concatenation **without** separator):
> - `fs::path("dir") /= "file.txt"` → `"dir/file.txt"` ✅
> - `fs::path("dir") += "file.txt"` → `"dirfile.txt"` ❌ (use `+=` only for suffixes like `p += ".bak"`)

---

## Part 4: Listing directories with `directory_iterator`

### What it is
`fs::directory_iterator` iterates over the immediate entries (files and subdirectories) of a directory. Each dereferenced element is a `fs::directory_entry`, which gives you its `.path()`, `.is_regular_file()`, `.is_directory()`, and `.file_size()`.

### Example (course style vs. range-for)

```cpp
#include <filesystem>
#include <iostream>

namespace fs = std::filesystem;

int main() {
    fs::path dir{ R"(C:\temp)" };

    if (!fs::exists(dir) || !fs::is_directory(dir)) {
        std::cout << "Not a valid directory\n";
        return 1;
    }

    // Modern range-based for (preferred over manual begin/end loop):
    for (const auto& entry : fs::directory_iterator{ dir }) {
        std::cout << entry.path().filename().string() << '\n';
    }
}
```

> [!TIP]
> - Passing a path that doesn't exist (or points to a file instead of a directory, as happened momentarily in the video!) causes `fs::directory_iterator{ dir }` to throw **`std::filesystem::filesystem_error`**. Either check `fs::is_directory(dir)` first, catch `fs::filesystem_error`, or pass a `std::error_code ec;` overload (`fs::directory_iterator(dir, ec)`) for non-throwing error handling!
> - Need to walk subdirectories too? Swap `fs::directory_iterator` for **`fs::recursive_directory_iterator`**.

<details><summary><b>Real scenario: firmware / log-directory scanner on embedded Linux</b></summary>

An automotive telematics service scans `/var/log/can/` on startup to find `.bin` trace files older than 7 days and delete them before the flash partition fills up. Using `fs::recursive_directory_iterator(log_dir, ec)` with `entry.path().extension() == ".bin"` and `fs::file_size(entry, ec)` avoids both POSIX `opendir` boilerplate and unhandled exceptions if a subdirectory has restricted permissions.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Using `#include <experimental/filesystem>` from older C++17 tutorials | Use standard `#include <filesystem>` and `namespace fs = std::filesystem;` with C++17+ |
| Passing a file path or non-existent directory to `directory_iterator` without handling errors | Verify `fs::is_directory(p)` first, catch `fs::filesystem_error`, or use the `std::error_code` overload |
| Using `+=` instead of `/=` to join directory and filename | Use `/` or `/=` to join path segments; use `+=` only to append characters/extensions |
| Assuming `fs::current_path()` is always the executable's folder | `current_path()` returns the process's **working directory** (which Visual Studio sets to the project folder, while terminal launches use wherever you ran the command) |
| Expecting `std::filesystem::path` constructor to validate the path on disk | `path` is lexical only — call `fs::exists(p)` to query the OS |

---

## Summary

- Use `#include <filesystem>` and `namespace fs = std::filesystem;` (C++17).
- `fs::path` manipulates paths portably without touching disk (`has_filename()`, `filename()`, `stem()`, `extension()`, `parent_path()`, component iteration).
- Compose paths with `/` and `/=` (inserts the native separator automatically); get the working directory with `fs::current_path()`.
- Traverse directories with `fs::directory_iterator` (or `fs::recursive_directory_iterator`), handling invalid paths via `fs::filesystem_error` or `std::error_code`.

---

## Check yourself

<details><summary>1. Does <code>std::filesystem::path p{ R"(Q:\fake\missing.txt)" };</code> throw an exception if drive <code>Q:</code> does not exist?</summary>

No. `fs::path` is purely a lexical string-like wrapper and never touches the disk. Only filesystem operations like `fs::directory_iterator(p)` or `fs::file_size(p)` query the OS and can fail.

</details>

<details><summary>2. What is the difference between <code>p /= "log.txt"</code> and <code>p += "log.txt"</code> when <code>p</code> is <code>"C:\\temp"</code>?</summary>

`p /= "log.txt"` inserts a directory separator → `"C:\temp\log.txt"`. `p += "log.txt"` concatenates directly → `"C:\templog.txt"`.

</details>

<details><summary>3. How can you use <code>fs::directory_iterator</code> without risking a thrown exception if the directory is missing or unreadable?</summary>

Pass a `std::error_code ec;` as the second argument: `fs::directory_iterator it(dir, ec); if (ec) { /* handle error */ }`. Nearly every `<filesystem>` function provides a dual throwing / `error_code` overload.

</details>

---

## Interview questions

<details><summary>How does C++17's <code>&lt;filesystem&gt;</code> library handle errors?</summary>

Almost every OS-interacting function in `std::filesystem` comes in two overloads: one that throws `std::filesystem::filesystem_error` on failure, and one that takes a `std::error_code&` out-parameter and reports failure without throwing (useful in `-fno-exceptions` environments or expected-failure paths like missing optional files).

</details>

<details><summary>What is the difference between <code>std::filesystem::path::string()</code> and <code>std::filesystem::path::native()</code>?</summary>

`native()` returns the OS's native string type (`const std::wstring&` on Windows, `const std::string&` on POSIX) with zero conversion. `string()` converts to `std::string` (narrow `char`) on all platforms.

</details>

<details><summary>Why can't you rely on <code>std::filesystem::current_path()</code> to locate assets stored next to your executable?</summary>

`current_path()` returns the process's **current working directory**, which depends on where the user or launcher invoked the program (not where the `.exe` binary lives).

</details>

<details><summary>What happens when you do <code>fs::path("/a/b") / "/c/d"</code>?</summary>

Because the right-hand operand `"/c/d"` is an **absolute** path (has a root directory), `operator/` **replaces** the left-hand path completely and produces `"/c/d"`, rather than `"/a/b/c/d"`.

</details>

---

## Related
- [Raw String Literals (C++11)](01-Raw-String-Literals.md)
- [Stream Error Handling & File Copy Utility](04-Stream-Error-Handling-and-File-Copy.md)
- [Range-Based For Loop](../02-Basic-Language-Facilities/09-Range-Based-For-Loop.md)
