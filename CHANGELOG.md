# Changelog

## 0.2.0 - product API namespace migration

**Breaking API change:** public functions and related identifiers now use the
`stabilora_*` / `STABILORA_*` namespace. See `docs/API_REFERENCE.md` for the
public API. No production algorithm was changed.

- Added the `Stabilora::Stabilora` CMake target, install rules and package config.
- Made tests opt-in and added isolated C header and C++ header checks.
- Historical ESP32-S3 results are retained but current-revision hardware status
  is HW NOT VERIFIED.
