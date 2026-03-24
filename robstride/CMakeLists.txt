cmake_minimum_required(VERSION 3.14)
project(test_robstride_only CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(CMAKE_CXX_COMPILER_ID MATCHES "(GNU|Clang)")
  add_compile_options(-Wall -Wextra)
endif()

find_package(Threads REQUIRED)

add_library(usbcan_device STATIC
  src/usbcan_device.cpp
)

target_include_directories(usbcan_device PUBLIC
  ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_link_libraries(usbcan_device PUBLIC Threads::Threads dl)

add_executable(test_robstride
  test/test_robstride.cpp
)

target_link_libraries(test_robstride PRIVATE usbcan_device)
