# Embedded C++ — Learning Path & Mini Projects

Plan v2.1 (2026-11-30). Replaces the 2025 "C++ Portfolio Plan", whose weekly cadence mixed
course work and project work. v1 is in git history (commit `dc1a916`).

## How this plan works

Three stages, **strictly in sequence**. Learning and projects do not overlap:

| Stage | What | Dates | Budget |
| --- | --- | --- | --- |
| 1 — Learn | Modern C++ course | Dec 1, 2026 – Jan 10, 2027 | 6 weeks · ~68 h |
| 2 — Learn | Zephyr RTOS course (Nordic, hands-on, real board) | Jan 11 – Feb 7, 2027 | 4 weeks · ~48 h |
| 3 — Build | Three embedded mini projects, one at a time | Feb 8 – May 23, 2027 | 15 weeks · ~180 h |
| — | Buffer for slips, or an optional fourth project | May 24 – Jun 27, 2027 | 5 weeks |

Rules:

- **No project work during Stages 1–2.** Course exercises are not projects; they stay with the course.
- **No new course during Stage 3.** Looking things up while building is expected; starting a course is not.
- **One project at a time.** A project is done when its acceptance tests pass on real hardware and it is tagged `v0.1.0` with a README. Then the next one starts.
- **A slip moves the next stage, it doesn't merge stages.** The June buffer absorbs it.
- **Hardware is bought when the stage that needs it starts**, not earlier. Each project's first
  week is planned to run without its hardware while it ships.

Weekly slots (12 h): Tue 19–21 · Thu 19–21 · Sat 09–13 · Sun 17–21.
No slots on Dec 24, Dec 25, Dec 31 or Jan 1.

---

## Stage 1 — Modern C++ course

**Course:** Udemy — *Quick Start to Modern C++ for Programmers* (Jan Schaffranek).
Exercises live in the course repo; finished exercises get committed there.

| By | Chapters | Topics |
| --- | --- | --- |
| Dec 13 | 2–4 | basics, namespaces, structs · pointers, references, heap, move semantics · STL containers, iterators, templates, spans |
| Dec 27 | 5–7 | strings, `string_view`, filesystem · algorithms, lambdas, chrono · classes, copy/move, inheritance, polymorphism, template classes |
| Jan 10 | 8–10 | concepts, folds, traits, variadics · smart pointers, `optional`/`variant`/`any`, ranges, `fmt` · threads, mutexes, async |

Slot use: Tue/Thu lessons, Sat/Sun exercises (write them, don't just watch). Free days
around the holidays (except the four blocked dates) are extra time for this stage.

**Done when:** all chapters watched, every exercise written and committed, certificate issued.
Chapter pacing is an estimate; the Dec 13 checkpoint shows whether it holds.

---

## Stage 2 — Zephyr RTOS course (Nordic Developer Academy)

Free, self-paced, every lesson ends in an exercise on the board. Certificate per course.

| Dates | Course | Nordic's estimate |
| --- | --- | --- |
| Jan 11 – Jan 24 | [nRF Connect SDK Fundamentals](https://academy.nordicsemi.com/courses/nrf-connect-sdk-fundamentals/) — 8 lessons: SDK + VS Code, GPIO + devicetree, app structure (Kconfig, overlays, CMake), logging, UART, I2C, threads, synchronization | 8–10 h |
| Jan 25 – Feb 7 | [nRF Connect SDK Intermediate](https://academy.nordicsemi.com/courses/nrf-connect-sdk-intermediate/) — 9 lessons: Zephyr beyond the basics (boot, threads, scheduler, data passing), debugging, custom board support, PWM, SPI, ADC, device drivers, sysbuild, **bootloaders and DFU/FOTA** | 10–12 h |

The budget (~48 h) is about twice Nordic's estimate, for exercises, debugging and notes.
Spend the extra on Intermediate Lesson 9 (bootloaders, MCUboot, DFU) — P2 builds on it.

Caveat: the nRF Connect SDK is Nordic's distribution of Zephyr. Devicetree, Kconfig, threads,
kernel objects and driver APIs are upstream Zephyr; build tooling (sysbuild, Partition Manager)
and some libraries are Nordic-specific. Keep a short note of the differences; **P1 uses
upstream Zephyr on an STM32** so the portfolio shows vendor-neutral Zephyr.

### Hardware for Stage 2 — order Dec 15

From the course pages and lesson pages (checked 2026-11-30):

| Item | Used in | Approx. |
| --- | --- | --- |
| **nRF52840 DK** (recommended) — or nRF54L15 DK | both courses | €45–60 |
| BME280 breakout with **both I2C and SPI** pins (Nordic names Waveshare 15231, Adafruit 2652, SparkFun BME280 breakout) | Fundamentals L6 (I2C), Intermediate L5 (SPI) | €8–20 |
| SG90 micro servo (or SG92R) | Intermediate L4, exercise 2 | €3–6 |
| Jumper wires, small breadboard, USB cable for the DK | wiring | €5–10 |
| **Total** | | **~€60–95** |

Which DK:

- **nRF52840 DK** — supported by both courses on every listed SDK version, has native USB (used by
  the "DFU over USB" exercise in Intermediate Lesson 9), and has the most community material.
- **nRF54L15 DK** — Nordic's newer generation, supported from nRF Connect SDK v2.8.0. To my
  knowledge the nRF54L15 has no native USB, so that one exercise may not apply — check the product
  page before choosing it.

Notes:

- The Thingy:91/53 exercise in Fundamentals L6 is an alternative to the BME280 one; the lesson
  says doing one of them is enough. No Thingy needed.
- The lesson pages don't state servo wiring or supply voltage; the SG90 is a 5 V-class servo,
  so read the exercise page before wiring it to the DK.
- No J-Link or extra board is listed; the DK has an on-board debugger.
- If the DK hasn't arrived by Jan 11: Fundamentals Lesson 1 (installing the SDK and VS Code)
  needs no board.

**Done when:** both courses' exercises completed on the board, both certificates issued, the
Nordic-vs-upstream note written.

Paid live alternatives (not chosen): Linux Foundation *Zephyr RTOS Programming* (AC6401),
Doulos *Zephyr Essentials*, inovex *Zephyr Essentials*.

---

## Stage 3 — Mini projects

### Why these three

Embedded postings in 2026 consistently ask for an RTOS (FreeRTOS/Zephyr), CAN/CAN-FD, embedded
Linux/Yocto, security (secure boot, OTA), and **bootloaders**. Bootloader requirements also
appear in automotive openings seen first-hand. The public sources are job-board and
career-blog analyses, not primary labour data, so treat them as indicative. The projects
cover that list, in modern C++ where it fits, and **connect into one small system**:

```
  P1 can-node (Zephyr, STM32)              P3 linux-gateway (C++20, Raspberry Pi)
  sensor → signals → CAN-FD  ───────────►  SocketCAN → decode → SOME/IP events
           ISO-TP + UDS server ◄─────────── UDS tester (C++)

  P2 can-bootloader (same STM32 + bench as P1)
  mini bootloader from scratch → MCUboot secure boot → UDS flash programming over CAN
```

Each project ends with: acceptance tests passing on hardware, a README with wiring diagram and
a short demo recording, and a `v0.1.0` tag.

Repo layout (this repo; each project folder has a README describing its subfolders):

```
projects/
  p1-can-node/          app/ (Zephyr: src/, boards/) · tests/ · dbc/ · host/ · docs/
  p2-can-bootloader/    mini-bootloader/ · app/ · keys/ (never committed) · flasher/ · tests/ · docs/
  p3-linux-gateway/     include/ · src/ · tests/ · cmake/ · examples/ · systemd/ · docs/
common/                 code shared by two or more projects (signal table, ISO-TP / UDS)
tools/                  shared host-side scripts
```

---

### P1 — can-node: Zephyr CAN-FD sensor node with UDS diagnostics

**Feb 8 – Mar 14 (5 weeks) · order hardware Feb 8**

**Goal:** a Zephyr application in C++ on an STM32 Nucleo that reads a sensor, publishes its
signals as CAN-FD frames, and answers a UDS subset over ISO-TP — tested from Linux with
independent tools.

**Employer relevance:** Zephyr, CAN-FD, threads/queues/devicetree on real hardware, and
automotive diagnostics.

**Hardware (order on Feb 8):**

| Item | Approx. |
| --- | --- |
| STM32 Nucleo with FDCAN (e.g. NUCLEO-G474RE) — check its Zephyr board page; a devicetree overlay may be needed to enable CAN | €20–30 |
| 2× CAN-FD transceiver breakouts + 120 Ω termination resistors | €10–20 |
| USB-CAN-FD adapter with Linux SocketCAN support (check FD support) | €30–80 |
| BME280 — reused from Stage 2 | €0 |
| Optional: 8-channel logic analyzer (sigrok-compatible) | €10–20 |
| **Total** | **~€60–150** |

**Architecture:**

- Upstream Zephyr (`west`), application in C++ (`CONFIG_CPP`); Zephyr's C APIs wrapped where it helps.
- Threads: sensor sampling → message queue → CAN TX; separate diagnostic thread.
- Signal layout (IDs, start bit, length, scaling) in **one `constexpr` table**, used by the encoder and later by P3's decoder.
- ISO-TP through Zephyr's ISO-TP subsystem; UDS server on top.
- UDS subset: `0x10` DiagnosticSessionControl, `0x3E` TesterPresent, `0x22` ReadDataByIdentifier
  (DID registry), correct negative response codes, session timeout.

**Milestones:**

- M1 (wk 1, hardware shipping): app skeleton and threads on `native_sim`. On arrival, same app on
  the Nucleo; CAN-FD frames visible in `candump`.
- M2 (wk 2): signal table; cyclic + on-change frames; host-side unit tests (ztest / twister).
- M3 (wk 3–4): ISO-TP + UDS subset; validated against `udsoncan` (Python) as an independent tester.
- M4 (wk 5): README (wiring, how to run, test evidence), demo recording, `v0.1.0`.

**Acceptance tests:**

- Frames decode correctly with `cantools` from a DBC written for the node.
- `udsoncan` gets correct positive responses for each service, correct NRCs for unknown DIDs or
  wrong sessions, and the session falls back to default after the timeout.
- Bus-off recovery: unplug and replug the bus; the node recovers without a reset.

**Out of scope:** SecurityAccess (`0x27`), DTCs, AUTOSAR stack.

---

### P2 — can-bootloader: from a bare-metal bootloader to secure flashing over CAN

**Mar 15 – Apr 18 (5 weeks) · no hardware to order — reuses the P1 bench**

**Goal:** understand and demonstrate bootloaders end to end on the same STM32: first a minimal
bootloader written from scratch, then MCUboot secure boot, then flash programming over CAN
via UDS — the way automotive ECUs are reprogrammed.

**Employer relevance:** bootloaders and firmware update (a recurring requirement in embedded and
automotive openings), secure boot, and UDS programming sequences. It is also the bridge toward
embedded security work.

**Architecture:**

- Flash layout documented in one place: bootloader / primary slot / secondary slot / scratch
  (check the STM32's flash size and page size against MCUboot's requirements).
- Part A — bare-metal mini bootloader (no Zephyr): image header with version + CRC, validation,
  vector-table relocation, stack-pointer setup, jump to the application.
- Part B — MCUboot with a Zephyr application (sysbuild), own signing key; test-and-confirm with
  automatic revert; downgrade prevention.
- Part C — UDS programming over CAN, reusing P1's ISO-TP/UDS code: programming session (`0x10`),
  erase via RoutineControl (`0x31`), `0x34` RequestDownload / `0x36` TransferData /
  `0x37` RequestTransferExit into MCUboot's secondary slot, then `0x11` ECUReset — MCUboot
  verifies the signature and swaps. A Python flasher on Linux drives the sequence.
- Service parameters, routine identifiers and NRC handling come from ISO 14229-1, not from memory.

**Milestones:**

- M1 (wk 1): Part A — mini bootloader boots a CRC-checked app; a corrupted app stays in the bootloader.
- M2 (wk 2): Part B — MCUboot; signed image boots; unsigned / wrong-key image refused (show the log);
  unconfirmed image reverts.
- M3 (wk 3–4): Part C — UDS download over CAN end to end with the Python flasher.
- M4 (wk 5): downgrade prevention; failure injection (CAN unplugged mid-transfer, reset during swap,
  corrupted block, wrong key); one-page threat model; README; `v0.1.0`.

**Acceptance tests:** every failure-injection case ends with the node running a valid, signed
image, and the flasher log shows it.

**Stretch:** SecurityAccess (`0x27`) seed/key gate in front of the programming session.

---

### P3 — linux-gateway: C++20 CAN → SOME/IP gateway on embedded Linux

**Apr 19 – May 23 (5 weeks) · order hardware Apr 19**

**Goal:** a modern-C++ service on a Raspberry Pi that receives P1's CAN-FD frames, decodes
them, publishes the signals as SOME/IP events, and acts as a UDS tester towards P1.

**Employer relevance:** modern C++ on embedded Linux, SocketCAN, SOME/IP (vsomeip),
cross-compilation, and optionally Yocto.

**Hardware (order on Apr 19):**

| Item | Approx. |
| --- | --- |
| Raspberry Pi 4 or 5 + PSU + SD card | €70–110 |
| CAN-FD HAT (MCP2518FD-based) | €20–40 |
| **Total** | **~€90–150** |

**Architecture:**

- RAII wrapper over the SocketCAN socket; reader on a `std::jthread` with `stop_token` shutdown.
- Bounded queue between reader and decoder (the v1 plan's `bounded_queue` idea, now with a real producer).
- Decoder driven by the same signal-table format as P1.
- SOME/IP events via vsomeip; a small subscriber demonstrates the data arriving.
- UDS tester over kernel ISO-TP (`CAN_ISOTP` socket) querying P1's DIDs.

**Milestones:**

- M1 (wk 1, hardware shipping): gateway core on the PC against recorded frames; on arrival, Pi + HAT
  up and `candump` sees P1. (WSL2's default kernel may not ship `vcan`; check with
  `sudo modprobe vcan` before relying on it.)
- M2 (wk 2–3): gateway core (socket wrapper, reader thread, queue, decoder) with unit tests (Catch2 / GoogleTest).
- M3 (wk 4): SOME/IP publishing + UDS tester against P1.
- M4 (wk 5): CMake cross-compile toolchain, systemd unit, README, `v0.1.0`.
- Stretch: a Yocto image that ships the gateway (only if M1–M4 finished on time; otherwise a P4 candidate).

**Acceptance tests:**

- Decoded values match P1's sensor readings within the signal resolution.
- The subscriber receives events at the rate P1 sends them; clean shutdown on SIGTERM.
- The UDS tester's results match `udsoncan` against the same node.

---

### P4 — optional (June buffer)

Only if P1–P3 are done on time. Pick based on what interviews and postings ask for, e.g.:
a Yocto image for P3 · a low-power BLE sensor on the nRF DK · Zephyr networking over Ethernet ·
UDS SecurityAccess on P1/P2.

---

## Hardware overview

Bought per stage, when that stage starts. Prices are rough and unverified.

| When | For | Approx. |
| --- | --- | --- |
| Dec 15, 2026 | Stage 2 — Nordic courses (DK, BME280, servo, wires) | €60–95 |
| Feb 8, 2027 | P1 — Nucleo, CAN-FD transceivers, USB-CAN-FD adapter (+ optional logic analyzer) | €60–150 |
| Mar 15, 2027 | P2 — nothing new, reuses the P1 bench | €0 |
| Apr 19, 2027 | P3 — Raspberry Pi + CAN-FD HAT | €90–150 |
| | **Total if every project goes ahead** | **~€210–395** |

---

## Repo Template (host-side C++: P3 and test tools)

Zephyr apps (P1, P2) use Zephyr's own CMake/`west` layout and `twister` for tests. P3 and any
host-side tools use this template.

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

# Example executable (rename per project)
add_executable(${PROJECT_NAME}_example src/main.cpp)
target_link_libraries(${PROJECT_NAME}_example PRIVATE ${PROJECT_NAME})

# Tests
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

**.gitignore** (per project)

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

**GitHub Actions: .github/workflows/ci.yml** (host-side projects)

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
        build: [Debug, Release]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Configure
        run: cmake -S . -B build -DCMAKE_BUILD_TYPE=${{ matrix.build }} -DPROJECT_BUILD_TESTS=ON
      - name: Build
        run: cmake --build build --parallel
      - name: Test
        run: ctest --test-dir build --output-on-failure
```

---

## Changes from plan v1

- Learning and projects are separate stages; v1 interleaved them every week.
- Added Stage 2 (Zephyr RTOS course, Nordic Developer Academy).
- Projects replaced with embedded, hardware-based ones. v1's `uds-lite` lives on inside P1 and P2,
  now on real CAN hardware; `logstorm`'s bounded queue and `jthread` ideas reappear in P3.
  `fastconf`, `tiny-asio-chat` and `micro-kalman` are dropped — desktop-only, and not what
  embedded postings ask for.
- P2 is a bootloader project (from-scratch basics → MCUboot → UDS flashing over CAN).
- Hardware is bought per stage, when the stage starts.
- CI matrix reduced to Ubuntu (the projects target Linux and embedded, not Windows/macOS).
