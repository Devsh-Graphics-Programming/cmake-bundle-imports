cmake_minimum_required(VERSION 4.2)
project(BundleSmoke C)

if(DEFINED sdk)
  find_package(Example CONFIG REQUIRED PATHS "${sdk}" NO_DEFAULT_PATH)
  file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/main.c" [=[
#include <vendor.h>
int example(void);
int main(void) { return example() == vendor() && vendor() == VENDOR_VALUE ? 0 : 1; }
]=])
  add_executable(smoke "${CMAKE_CURRENT_BINARY_DIR}/main.c")
  target_link_libraries(smoke PRIVATE Example::example Example::extra)
else()
  set(vendor_dir "${CMAKE_CURRENT_BINARY_DIR}/vendor")
  file(MAKE_DIRECTORY "${vendor_dir}/include" "${vendor_dir}/generated")
  file(WRITE "${vendor_dir}/include/vendor.h" "#include <vendor-config.h>\nint vendor(void);\n")
  file(WRITE "${vendor_dir}/generated/vendor-config.h" "#define VENDOR_VALUE 42\n")
  file(WRITE "${vendor_dir}/vendor.c" "int vendor(void) { return 42; }\n")
  add_library(vendor_build STATIC "${vendor_dir}/vendor.c")
  set_target_properties(vendor_build PROPERTIES ARCHIVE_OUTPUT_DIRECTORY "${vendor_dir}")
  add_library(Vendor::vendor STATIC IMPORTED)
  set_target_properties(Vendor::vendor PROPERTIES
    IMPORTED_LOCATION "${vendor_dir}/${CMAKE_STATIC_LIBRARY_PREFIX}vendor_build${CMAKE_STATIC_LIBRARY_SUFFIX}"
    INTERFACE_INCLUDE_DIRECTORIES "$<$<CONFIG:Release>:${vendor_dir}/include;${vendor_dir}/generated>")
  add_dependencies(Vendor::vendor vendor_build)
  add_library(Vendor::compile INTERFACE IMPORTED)
  target_link_libraries(Vendor::compile INTERFACE "$<COMPILE_ONLY:Vendor::vendor>")

  file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/example.c"
    "int vendor(void);\nint example(void) { return vendor(); }\n")
  add_library(example STATIC "${CMAKE_CURRENT_BINARY_DIR}/example.c")
  target_link_libraries(example PRIVATE Vendor::vendor PUBLIC
    "$<INSTALL_INTERFACE:Vendor::compile>")

  add_library(extra INTERFACE)
  target_link_libraries(extra INTERFACE Vendor::vendor)
  install(TARGETS example EXPORT ExampleTargets)
  install(TARGETS extra EXPORT ExtraTargets)
  install(EXPORT ExampleTargets NAMESPACE Example:: DESTINATION lib/cmake/example)
  install(EXPORT ExtraTargets NAMESPACE Example:: DESTINATION lib/cmake/example)
  file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/ExampleConfig.cmake" [=[
include("${CMAKE_CURRENT_LIST_DIR}/ExampleTargets.cmake")
include("${CMAKE_CURRENT_LIST_DIR}/ExtraTargets.cmake")
]=])
  install(FILES "${CMAKE_CURRENT_BINARY_DIR}/ExampleConfig.cmake" DESTINATION lib/cmake/example)
  include(../BundleImportedTargets.cmake)
endif()
