---
title: chrono, filesystem, span
order: 6
---

# Chapter: chrono, filesystem, span

Essential C++11/17/20 utilities for **time**, **paths**, and **array views**.

## `std::chrono`

```cpp
#include <chrono>
using namespace std::chrono_literals;

auto start = std::chrono::steady_clock::now();
do_work();
auto elapsed = std::chrono::steady_clock::now() - start;
std::println("{} ms", duration_cast<milliseconds>(elapsed).count());

std::this_thread::sleep_for(100ms);
```

| Clock | Use |
|-------|-----|
| `steady_clock` | Benchmarks — monotonic |
| `system_clock` | Wall time — can jump (NTP) |
| `high_resolution_clock` | Alias to one of above |

### Time Points and Durations

```cpp
using days = std::chrono::duration<int, std::ratio<86400>>;
auto d = days{1};

auto now = std::chrono::system_clock::now();
std::time_t t = std::chrono::system_clock::to_time_t(now);
```

C++20 **`chrono` calendar** — `year_month_day`, time zones (`zoned_time`).

## `std::filesystem` (C++17)

```cpp
#include <filesystem>
namespace fs = std::filesystem;

fs::path p = "data/config.json";
if (fs::exists(p)) {
    auto size = fs::file_size(p);
    auto parent = p.parent_path();
}

fs::create_directories("out/logs");
fs::copy_file("a.txt", "b.txt", fs::copy_options::overwrite_existing);

for (const auto& entry : fs::recursive_directory_iterator("src")) {
  if (entry.path().extension() == ".cpp")
        std::println("{}", entry.path());
}
```

Cross-platform paths — prefer `/` in literals; `path` normalizes.

## `std::span` (C++20)

```cpp
#include <span>

void sum(std::span<const int> data) {
    long total = 0;
    for (int x : data) total += x;
}

std::vector<int> v{1, 2, 3};
int arr[] = {4, 5, 6};
sum(v);
sum(arr);

std::span<int> window{v.data() + 1, 2};  // mutable subview
```

Replaces `(T* ptr, size_t n)` pairs — bounds-aware API.

### `std::mdspan` (C++23)

Multidimensional span for matrices/tensors.

## Putting It Together

```cpp
auto log_path = fs::path{"logs"} / "app.log";
auto t0 = std::chrono::steady_clock::now();

std::vector<std::byte> buffer(4096);
std::span<std::byte> chunk{buffer};
read_chunk(chunk);

auto ms = duration_cast<milliseconds>(std::chrono::steady_clock::now() - t0);
std::println("read {} bytes in {} ms", chunk.size(), ms.count());
```

## Chapter Summary

- **`chrono`** — type-safe durations; `steady_clock` for timing
- **`filesystem`** — portable path operations
- **`span`** — non-owning array view; prefer over raw pointer + size

**Next:** [Template Fundamentals](../templates/01-template-fundamentals.html)
