# Build system
cmake_minimum_required(VERSION 3.10)

# Project Name
project(AreaAllocator)

# C++ Version Standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True) 

# Include the "include" directory for header files
include_directories(include);

# Define the executable and the source files
add_executable(ArenaBenchmark src/main.cpp) 