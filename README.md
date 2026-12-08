# Stabilora
![CI](https://github.com/Vanderhell/stabilora/actions/workflows/ci.yml/badge.svg) ![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg) ![Language](https://img.shields.io/badge/language-C99-informational.svg)

![Stabilora banner](docs/banner.svg)

Output clamping, debounce, dual-threshold qualification, histogram clipping, checked shifts, and capped timeout control.

## Why it exists

Digital inputs and actuator outputs need stable bounded transitions under noisy conditions.

## What is included

- Six independently linkable C99 functions in separate translation units.
- Deterministic integer behavior and explicit failure/output contracts.
- No mandatory heap, threads, operating-system services, or external libraries.
- A static CMake library and optional host tests.

## Quick start

```sh
cmake -S . -B build -DSTABILORA_BUILD_TESTS=ON -DSTABILORA_STRICT_WARNINGS=ON
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

For package integration, call `find_package(Stabilora CONFIG REQUIRED)` and link `Stabilora::Stabilora`. Tests are opt-in and off by default. For selective integration, include the operation header and compile its source file plus documented helper sources.

## Consume Stabilora

CMake package:

```cmake
find_package(Stabilora CONFIG REQUIRED)
target_link_libraries(your_target PRIVATE Stabilora::Stabilora)
```

`add_subdirectory()` is also supported. Both dependency paths need only a C compiler when `STABILORA_BUILD_TESTS=OFF` (the default). Enabling the optional tests also enables the C++ compiler for the header smoke test.

For direct C99 integration, include only the operation header and compile its matching source. `stabilora_timeout_backoff_cap_u32` also requires `src/stabilora_checked_shl_u32.c`.
## Documentation

## Validation status

## License

Apache License 2.0, copyright Vanderhell. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Contribution guidance: [CONTRIBUTING.md](CONTRIBUTING.md). Security reporting: [SECURITY.md](SECURITY.md).
