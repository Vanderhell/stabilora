set(ROOT "${CMAKE_CURRENT_LIST_DIR}/../../..")
set(HW_TEST_SOURCES
"${ROOT}/tests/test_control_output_clamp_i32.c"
"${ROOT}/tests/test_debounce_counter_bool.c"
"${ROOT}/tests/test_debounce_dual_threshold_i32.c"
"${ROOT}/tests/test_hist_clip_limit_u32.c"
"${ROOT}/tests/test_checked_shl_u32.c"
"${ROOT}/tests/test_timeout_backoff_cap_u32.c"
)
set(HW_LIBRARY_SOURCES
"${ROOT}/src/stabilora_control_output_clamp_i32.c"
"${ROOT}/src/stabilora_debounce_counter_bool.c"
"${ROOT}/src/stabilora_debounce_dual_threshold_i32.c"
"${ROOT}/src/stabilora_hist_clip_limit_u32.c"
"${ROOT}/src/stabilora_checked_shl_u32.c"
"${ROOT}/src/stabilora_timeout_backoff_cap_u32.c"
)
idf_component_register(SRCS "runner.c" "hw_trace.c" ${HW_TEST_SOURCES} ${HW_LIBRARY_SOURCES}
  INCLUDE_DIRS "${ROOT}/include")
set_source_files_properties("runner.c" ${HW_TEST_SOURCES} ${HW_LIBRARY_SOURCES}
  PROPERTIES COMPILE_OPTIONS "-std=gnu99;-O3;-UNDEBUG")
set_source_files_properties(${HW_LIBRARY_SOURCES}
  PROPERTIES COMPILE_OPTIONS "-std=gnu99;-O3;-UNDEBUG;-finstrument-functions" )
set_source_files_properties("${ROOT}/tests/test_control_output_clamp_i32.c" PROPERTIES COMPILE_DEFINITIONS main=hw_test_0)
set_source_files_properties("${ROOT}/tests/test_debounce_counter_bool.c" PROPERTIES COMPILE_DEFINITIONS main=hw_test_1)
set_source_files_properties("${ROOT}/tests/test_debounce_dual_threshold_i32.c" PROPERTIES COMPILE_DEFINITIONS main=hw_test_2)
set_source_files_properties("${ROOT}/tests/test_hist_clip_limit_u32.c" PROPERTIES COMPILE_DEFINITIONS main=hw_test_3)
set_source_files_properties("${ROOT}/tests/test_checked_shl_u32.c" PROPERTIES COMPILE_DEFINITIONS main=hw_test_4)
set_source_files_properties("${ROOT}/tests/test_timeout_backoff_cap_u32.c" PROPERTIES COMPILE_DEFINITIONS main=hw_test_5)
