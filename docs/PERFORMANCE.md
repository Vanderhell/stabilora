# Performance

No per-function cycle benchmark, isolated library flash/RAM attribution, or stack measurement was performed in the 2026-12-08 ESP32-S3 correctness run. The test firmware image was 183,952 bytes in total; that includes the ESP-IDF runtime and test harness and is not the library-only footprint.

## ESP32-S3 API profiling - 2026-12-09

Measured on the ESP32-S3 revision v0.2 at 240 MHz using ESP-IDF 5.5.1 and Xtensa GCC 14.2.0 (`-O3`). Profiling is opt-in in the hardware project (`-D HW_PROFILE_MODE=ON`); the normal hardware test build does not compile profiler hooks or skip test cases. The profile build applied `-finstrument-functions` to library translation units. Values are observed cycles per call (mean, minimum and maximum) for calls reached by those tests. The instrumentation excludes each function's own entry/exit hook work from its local interval, but nested library calls are included and their profiler hook work can affect the caller interval. Maximum values are observations, not worst-case execution-time bounds. A call count of zero means the profile test set did not reach that API.

The uninstrumented validation link map attributes **365 bytes of linked flash sections** and **0 bytes of linked static RAM sections** to `6` production source objects. These are source-object contributions from the test-linked build, not a universal full-library package size. Runtime, test harness and profiler sections are excluded. Stack usage was not measured.

| Public API | Calls | Mean cycles | Minimum | Maximum |
|---|---:|---:|---:|---:|
| `stabilora_checked_shl_u32` | 1136653 | 49 | 43 | 1516 |
| `stabilora_control_output_clamp_i32` | 1000006 | 42 | 38 | 1478 |
| `stabilora_debounce_counter_bool` | 2126 | 58 | 46 | 836 |
| `stabilora_debounce_dual_threshold_i32` | 5178 | 51 | 36 | 550 |
| `stabilora_hist_clip_limit_u32` | 20009 | 3259 | 44 | 5015 |
| `stabilora_timeout_backoff_cap_u32` | 2666037 | 138 | 43 | 1784 |
