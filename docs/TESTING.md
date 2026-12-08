# Testing

## Build and run

The library test suite is registered with CTest. A strict Release build can be configured and run with:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DSTABILORA_BUILD_TESTS=ON -DSTABILORA_STRICT_WARNINGS=ON
cmake --build build --config Release --parallel
ctest --test-dir build --config Release --output-on-failure
```

Use a separate build directory for Debug builds. With a single-configuration generator, set CMAKE_BUILD_TYPE to Debug or Release at configure time. With a multi-configuration generator, select the configuration with --config for build and -C for CTest.

Test cases are maintained in the tests directory. Optional extended or compiler-specific test targets are controlled by the CMake options documented in the root CMakeLists.txt.

## Direct-call coverage and sanitizer validation ? 2026-12-08

- Direct API call scan: 6/6 public callable functions are called from test source compiled into a CTest-registered executable. This records direct call coverage; it is not branch or exhaustive correctness coverage.
- Sanitizers: MSYS2 Clang 22.1.7, Debug, `-fsanitize=address,undefined` ? configure, build and all registered CTest tests passed.
- Host matrix: GCC 16.1.0 and Clang 22.1.8 (Windows GNU target), Debug and Release; MSVC 19.42.34444.0, Debug and Release ? configure, build and CTest passed.

## ESP32-S3 validation (2026-12-08)

A dedicated ESP-IDF firmware executed all six direct C test programs on ESP32-S3 revision v0.2. Result: `STABILORA_HW_ALL_PASS|passed=6/6|first_failed=0`. The firmware was built with ESP-IDF 5.5.1, Xtensa GCC 14.2.0, C99 test compilation, `-O3`, and `-UNDEBUG`; the observed CPU frequency was 240 MHz. The resulting app image was 183,952 bytes. The harness called each existing test main and kept its checks active; it did not synthesize extra test cases.

The hardware runner and build instructions are in `tests/hardware_esp32s3/`. For app-only flashing, use the generated `.bin` at offset `0x10000`; do not flash the harness partition table when using the existing board layout.

Per-function cycle timings, isolated library flash/RAM contribution, and stack usage were not measured in this run.
