# C++ Portfolio Plan & Project Specs

This package includes:

* **LEARNING\_PLAN.md** – your 8‑week, 6 hrs/week modern C++ upskilling plan mapped to the Udemy course.
* **Repo template** – CMake + CI + linting + test framework.
* **Five project specs** – fastconf, logstorm, tiny-asio-chat, micro-kalman, uds-lite – each with scope, architecture, acceptance tests, milestones, and first issues.

Use this as the source-of-truth to spin up repos quickly.

---

## LEARNING\_PLAN.md (copy into a new file)

```markdown
# Modern C++ Upskilling Plan (8 weeks, 6 hrs/week)

**Primary course:** Udemy – *Quick Start to Modern C++ for Programmers* (use as your main learning engine).
**Support:** cppreference.com for APIs; Compiler Explorer for experiments.

## Weekly cadence (each week = ~6 hrs)
- **2 hrs Learning** (course videos + notes)
- **2 hrs Exercises** (small code kata from the week’s topic)
- **2 hrs Project work** (progress one of the portfolio projects)

## Week 1 – Core C++ vs C, RAII, strings & containers
- Course: Intro, types, references, RAII, `std::string`, `std::vector`, iterators.
- Exercises: replace C char* manipulation with `std::string`; implement a safe file wrapper (RAII).
- Project: bootstrap **fastconf** repo; parse key=value lines into a map.

## Week 2 – Classes, constructors/destructors, smart pointers
- Course: classes, ctors/dtors, copy vs move, `unique_ptr`/`shared_ptr`.
- Exercises: build a small resource owner type (socket/file) using RAII; rule of 0/3/5 demo.
- Project: **fastconf** sections + lookup API; add GoogleTest/Catch2.

## Week 3 – OOP, operator overloading, `auto` & range-for, lambdas
- Course: inheritance, virtuals, operator overloading, lambdas, `std::function`.
- Exercises: `Shape` hierarchy; overloaded `<<` for printing.
- Project: start **logstorm** skeleton; add CLI parsing & file scanning.

## Week 4 – Templates intro & STL algorithms
- Course: function/class templates, type deduction, basic specialization, algorithms.
- Exercises: templated `Optional<T>` or `Box<T>`; use `std::transform`, `std::accumulate`.
- Project: **fastconf** error model with line/column and exceptions.

## Week 5 – Ranges (if compiler supports), iterators, concepts (light)
- Course: ranges, views, concepts overview.
- Exercises: write a simple view-like filter over lines; constrain a template with a concept.
- Project: **logstorm** pipeline skeleton; thread-safe queue.

## Week 6 – Move semantics deep dive; `std::string_view`; `constexpr`
- Course: rvalue refs, `std::move`, `string_view`, small object optimization anecdotes.
- Exercises: measure copies vs moves (compile-time counters); convert parser to `string_view`-based.
- Project: **tiny-asio-chat** repo init; echo server.

## Week 7 – Concurrency basics: `std::thread`, `jthread`, futures/async
- Course: threads, futures, atomics basics, structured concurrency.
- Exercises: parallel file count; timed cancellation with `jthread` stop_token.
- Project: **logstorm** multi-thread parse + aggregate.

## Week 8 – Wrap-up, polishing, documentation, CI, releases
- Course: exceptions vs error codes; modules overview (optional), tooling.
- Exercises: add sanitizers & clang-tidy; write a Design Notes doc.
- Project: tag v0.1.0 of **fastconf** and **logstorm**; draft READMEs and release artifacts.

## Milestones
- **End W2:** fastconf minimal parser + tests.
- **End W4:** fastconf v0.1.0 (sections, lookup, errors).
- **End W6:** tiny-asio-chat echo prototype.
- **End W8:** logstorm v0.1.0 + CI + docs.

```

---

## Repo Template (copy these into each new project)

**Directory layout**

```
project/
  CMakeLists.txt
  /src
  /include/project
  /tests
  /examples
  /cmake
  .clang-tidy
  .gitignore
  LICENSE
  README.md
```

**CMakeLists.txt**

```cmake
cmake_minimum_required(VERSION 3.20)
project(project LANGUAGES CXX VERSION 0.1.0)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

option(PROJECT_BUILD_TESTS "Build tests" ON)

# Warnings
if (MSVC)
  add_compile_options(/W4 /permissive-)
else()
  add_compile_options(-Wall -Wextra -Wpedantic -Wconversion -Wsign-conversion)
endif()

# Library
add_library(${PROJECT_NAME} INTERFACE)
target_include_directories(${PROJECT_NAME} INTERFACE ${CMAKE_CURRENT_SOURCE_DIR}/include)

# Example executable (rename per repo)
add_executable(${PROJECT_NAME}_example src/main.cpp)
target_link_libraries(${PROJECT_NAME}_example PRIVATE ${PROJECT_NAME})

# Tests (Catch2 header-only or add_subdirectory)
if (PROJECT_BUILD_TESTS)
  enable_testing()
  add_executable(${PROJECT_NAME}_tests tests/tests.cpp)
  target_link_libraries(${PROJECT_NAME}_tests PRIVATE ${PROJECT_NAME})
  add_test(NAME ${PROJECT_NAME}_tests COMMAND ${PROJECT_NAME}_tests)
endif()
```

**.clang-tidy**

```yaml
Checks: >-
  bugprone-*,performance-*,readability-*,modernize-*,cppcoreguidelines-*,
  -cppcoreguidelines-avoid-non-const-global-variables,
  -cppcoreguidelines-owning-memory
WarningsAsErrors: '*'
HeaderFilterRegex: '.*'
FormatStyle: none
```

**.gitignore**

```
/build/
/.cache/
/.vscode/
/.idea/
*.user
*.swp
*.swo
*.DS_Store
```

**GitHub Actions: .github/workflows/ci.yml**

```yaml
name: ci
on:
  push:
  pull_request:
jobs:
  build-test:
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
        build: [Debug, Release]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: hendrikmuhs/ccache-action@v1.2
      - name: Configure
        run: cmake -S . -B build -DCMAKE_BUILD_TYPE=${{ matrix.build }} -DPROJECT_BUILD_TESTS=ON
      - name: Build
        run: cmake --build build --config ${{ matrix.build }} --parallel
      - name: Test
        run: ctest --test-dir build --output-on-failure --build-config ${{ matrix.build }}
```

**README.md (skeleton)**

````markdown
# project

Short description.

## Build
```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
````

## Test

```bash
ctest --test-dir build --output-on-failure
```

## License

MIT

```
```

**src/main.cpp**

```cpp
#include <iostream>
int main() { std::cout << "hello\n"; }
```

**tests/tests.cpp**

```cpp
#include <cassert>
int main() {
  assert(true);
  return 0;
}
```

---

## Project 1 — fastconf (Modern config parser)

**Goal**: Library + CLI to parse INI and a small JSON subset with RAII and strong error reporting.

### Scope & Features

* Parse key=value files with sections: `[section] key = value`.
* JSON subset: strings, numbers, booleans, arrays.
* API: `Config cfg = parse(path); auto v = cfg.get<int>("section.key", 42);`
* CLI: `fastconf dump <path> --format json`.

### Architecture

* `lexer` (string\_view-based), `parser` (recursive descent), `config` model.
* Errors: exception `parse_error{line, column, message}`.
* No dynamic allocation in hot loops where possible; use `string_view` slices.

### Acceptance Tests

* Loads INI with sections and whitespace variants.
* Missing key returns default.
* Malformed input throws with correct line/column.
* CLI outputs canonical JSON for same input.

### Milestones

* M1: minimal INI parser + tests.
* M2: sections + lookup path.
* M3: JSON subset + CLI tool.
* M4: docs + v0.1.0 release.

### First Issues

* Add `--help` to CLI.
* Implement `get<T>` with specializations for int/double/bool/string.
* Fuzz test with random whitespace/newline permutations.

### Starter Snippets

```cpp
// include/fastconf/config.hpp
#pragma once
#include <string>
#include <string_view>
#include <unordered_map>
#include <variant>
namespace fastconf {
using value = std::variant<std::string,double,bool>;
struct config {
  std::unordered_map<std::string, value> kv; // use dotted keys section.key
  template<class T>
  T get(std::string_view key, T def) const;
};
}
```

---

## Project 2 — logstorm (Multithreaded log analyzer)

**Goal**: Ingest large log files and compute stats concurrently.

### Scope & Features

* Producer reads file → N parser workers → aggregator.
* Metrics: top N tags, error rate per minute, latency histogram.
* CLI: `logstorm analyze <file> --threads N --top 20`.

### Architecture

* Thread-safe queue (`std::mutex` + `std::condition_variable`).
* Cancellation via `std::jthread` and `stop_token`.
* Aggregation with atomic counters or sharded maps.

### Acceptance Tests

* Deterministic results with fixed input.
* Speedup with `--threads > 1` on multicore.
* Graceful Ctrl+C stop.

### Milestones

* M1: single-thread parse & metrics.
* M2: multi-thread pipeline.
* M3: CLI + JSON report.
* M4: perf notes + v0.1.0.

### First Issues

* Implement bounded queue.
* Add JSON metrics export.
* Add histogram type with fixed buckets.

### Starter Snippet

```cpp
// include/logstorm/queue.hpp
#pragma once
#include <condition_variable>
#include <mutex>
#include <queue>
#include <optional>

template<class T>
class bounded_queue {
  std::mutex m; std::condition_variable cvp, cvc; std::queue<T> q; size_t cap; bool closed=false;
public:
  explicit bounded_queue(size_t c):cap(c){}
  bool push(T v){
    std::unique_lock lk(m);
    cvp.wait(lk,[&]{return q.size()<cap || closed;});
    if(closed) return false; q.push(std::move(v)); cvc.notify_one(); return true;
  }
  std::optional<T> pop(){
    std::unique_lock lk(m);
    cvc.wait(lk,[&]{return !q.empty() || closed;});
    if(q.empty()) return std::nullopt; T v=std::move(q.front()); q.pop(); cvp.notify_one(); return v;
  }
  void close(){ std::scoped_lock lk(m); closed=true; cvp.notify_all(); cvc.notify_all(); }
};
```

---

## Project 3 — tiny-asio-chat (Coroutine chat server & client)

**Goal**: Async TCP chat with rooms and private messages using standalone Asio + coroutines.

### Scope & Features

* Server: rooms, broadcast, `/nick`, `/join`, `/msg`, `/who`.
* Client: simple TUI, reconnect, heartbeat pings.
* Optional TLS.

### Architecture

* `asio::awaitable<void> session(tcp::socket)`; a room registry; message broadcast.
* Back-pressure: `async_write` per-connection queue.
* Clean shutdown with cancellation.

### Acceptance Tests

* Multiple clients can join and chat in rooms.
* Idle clients time out.
* Server restart doesn’t crash clients (reconnect logic).

### Milestones

* M1: echo server `co_await`.
* M2: multi-client broadcast.
* M3: rooms + commands.
* M4: client TUI + v0.1.0.

### First Issues

* Implement command parser.
* Add ping/heartbeat.
* Add TLS handshake (optional).

### Starter Snippet

```cpp
// src/server.cpp (sketch)
#include <asio.hpp>
using asio::ip::tcp;

asio::awaitable<void> session(tcp::socket sock) {
  try {
    char data[1024];
    for(;;){
      std::size_t n = co_await sock.async_read_some(asio::buffer(data), asio::use_awaitable);
      co_await async_write(sock, asio::buffer(data, n), asio::use_awaitable);
    }
  } catch(...) {}
}
```

---

## Project 4 — micro-kalman (Fixed-size linear algebra + Kalman)

**Goal**: Tiny fixed-size `Matrix<T,R,C>` + Kalman demo (1D/2D).

### Scope & Features

* `Matrix<T,R,C>` with stack storage; operators `+ - *` (subset).
* `constexpr` constructors; bounds-checked `operator()` in Debug.
* Kalman filter demo reading CSV; output filtered path.

### Architecture

* Expression templates (optional) for minimal temp allocations.
* Separate `kalman.hpp` implementing predict/update.

### Acceptance Tests

* Matrix ops vs precomputed results.
* Kalman recovers near-true trajectory with Gaussian noise input.

### Milestones

* M1: matrix ops + tests.
* M2: Kalman 1D; CSV IO.
* M3: 2D demo; performance notes.

### First Issues

* Implement `operator*` (mat×mat, mat×vec).
* Add compile-time dimension checks with `static_assert`.
* Provide CSV loader utility.

### Starter Snippet

```cpp
// include/mk/matrix.hpp
#pragma once
#include <array>
#include <cstddef>
#include <cassert>

template<typename T, std::size_t R, std::size_t C>
struct Matrix {
  std::array<T, R*C> d{};
  constexpr T& operator()(std::size_t r, std::size_t c){ assert(r<R && c<C); return d[r*C+c]; }
  constexpr const T& operator()(std::size_t r, std::size_t c) const { assert(r<R && c<C); return d[r*C+c]; }
};
```

---

## Project 5 — uds-lite (UDS protocol subset simulator)

**Goal**: Emulate ECU services over TCP; client tool sends requests/decodes responses.

### Scope & Features

* Implement subset: `DiagnosticSessionControl (0x10)`, `ReadDataByIdentifier (0x22)`, `TesterPresent (0x3E)`.
* Server: UDS service state machine with timing; Client: simple CLI.

### Architecture

* Clear layering: transport (TCP) → ISO-TP-like framing (optional) → UDS service.
* Use `std::variant` for request/response types; visitors for handling.

### Acceptance Tests

* Happy-path request/response for each service.
* Negative response codes for invalid DIDs.
* Timeout handling for inactive sessions.

### Milestones

* M1: message framing + basic server.
* M2: services 0x10, 0x3E.
* M3: service 0x22 + DID registry.
* M4: docs + v0.1.0.

### First Issues

* Define message structs and encoder/decoder.
* Implement DID registry mapped to lambdas that return bytes.
* Add Wireshark decode notes in README.

### Starter Snippet

```cpp
// include/uds/messages.hpp
#pragma once
#include <cstdint>
#include <vector>
namespace uds {
struct DSC { uint8_t subfunction; };
struct RDBI { uint16_t did; };
struct TesterPresent { uint8_t zero{0}; };
}
```

---

## How to Use This Package

1. Create a new GitHub repo per project.
2. Copy the **Repo Template** files; rename `project` → your repo name.
3. Paste the relevant **Starter Snippets** into `/include` and `/src`.
4. Open the **First Issues** as GitHub issues.
5. Track milestones; tag `v0.1.0` when acceptance tests pass.

---

## License

You can publish these projects under MIT (recommended) or Apache-2.0. Add the license file at repo root.
