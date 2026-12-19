# Chapter: Strings, string_view, and format

Modern C++ string handling avoids unnecessary copies and unsafe `printf` patterns.

## `std::string`

```cpp
#include <string>

std::string s = "hello";
s += " world";
s.append("!");
s.substr(0, 5);
s.find("world");

for (char c : s) { /* ... */ }
```

Owning, mutable, heap-backed (typically).

## `std::string_view` (C++17)

Non-owning pointer + length:

```cpp
#include <string_view>

void print(std::string_view sv) {
    std::println("{}", sv);  // no copy from string or literal
}

print("literal");
print(std::string{"temp"});  // OK — string lives through call

std::string big = load_file();
std::string_view piece{big.data(), 10};  // view into big — must outlive use
```

**Never** return `string_view` to local `string` data.

## `std::format` (C++20) / `std::print` (C++23)

```cpp
#include <format>
#include <print>

std::string msg = std::format("Hello, {}! Answer={}", "world", 42);
std::println("{:>8.2f}", 3.14159);  // width 8, 2 decimals

struct Point { int x, y; };
template<>
struct std::formatter<Point> : std::formatter<std::string> {
    auto format(Point p, std::format_context& ctx) const {
        return std::format_to(ctx.out(), "({}, {})", p.x, p.y);
    }
};
```

Type-safe vs `printf` format string bugs.

## Conversion

```cpp
int n = std::stoi("42");
std::string s = std::to_string(3.14);

// C++17
if (auto opt = std::from_chars(sv.data(), sv.data() + sv.size(), n); 
    opt.ec == std::errc{}) { /* parsed */ }
```

`from_chars` — no locale, no allocation — fast parsing.

## Encoding Note

`std::string` is byte-oriented. Unicode text may use `char8_t` / `std::u8string` (C++20) or external libraries (ICU, utf8cpp).

## `std::regex`

```cpp
#include <regex>
std::regex re{R"(\d+)"};
if (std::regex_search(text, match, re)) { /* ... */ }
```

Heavy — consider RE2 or other libs for production.

## Afire Engine in Practice

Afire implements its own string types that mirror `std::string` and `std::string_view`:

**`Utf8String`** — owns a null-terminated UTF-8 buffer backed by `Array<char>`:

```cpp
// afire/include/afire/core/Utf8String.hpp
class Utf8String {
    Array<char> bytes;
public:
    [[nodiscard]] const char* CStr() const noexcept;
    void AppendUtf8(const char* utf8);
    void AppendCodepoint(std::uint32_t cp);  // writes UTF-8 encoding
};
```

`GameObject::name`, asset paths, and UI labels all use `Utf8String`.

**`Utf8StringView`** — non-owning borrow, like `std::string_view`:

```cpp
class Utf8StringView {
    const char* ptr;
public:
    constexpr Utf8StringView(const char* utf8) noexcept;
    Utf8StringView(const Utf8String& s) noexcept;  // borrows from owner
};
```

UI renderers take `Utf8StringView` for labels and button text — no copy when the source `Utf8String` already exists.

**Standard library strings** appear at boundaries: `std::string_view` in `CoreClrHost` for .NET interop error messages; `std::filesystem::path` for file operations.

**Formatting** — Afire does not use `std::format` everywhere; debug output and UI text often build `Utf8String` incrementally. Compare this to the `std::print` / `std::format` style from this chapter when choosing string strategy in new code.

**Lifetime rule** — a `Utf8StringView` must not outlive its `Utf8String` owner, exactly like `string_view` must not outlive `string`.

## Chapter Summary

- Pass read-only text as **`string_view`**
- **`format` / `print`** for type-safe output
- **`from_chars`** for fast numeric parse
- Watch **lifetime** when using views

**Next:** [chrono, filesystem, span](06-chrono-filesystem-span.md)
