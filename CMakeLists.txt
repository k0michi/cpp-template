cmake_minimum_required(VERSION 3.25)

project(CppTemplate LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_executable(app
  src/main.cc
)

target_include_directories(app PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/include)