cmake_minimum_required(VERSION 3.20)

project(cpu-rasterizer LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)

set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(rasterizer src/main.cpp)

if(MSVC)
    target_compile_options(rasterizer PRIVATE /W4 /permissive-)
endif()