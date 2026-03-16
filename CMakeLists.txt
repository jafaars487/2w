cmake_minimum_required(VERSION 3.20)
project(add_record LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(NOT EXISTS "${CMAKE_SOURCE_DIR}/OpenXLSX/CMakeLists.txt")
    message(FATAL_ERROR "OpenXLSX not found. Clone it into ${CMAKE_SOURCE_DIR}/OpenXLSX before configuring.")
endif()

add_subdirectory(OpenXLSX)

add_executable(add_record
    .github/workflows/add_record.cpp
)

target_link_libraries(add_record PRIVATE OpenXLSX::OpenXLSX)
