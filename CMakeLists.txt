# 1. Specify the minimum required CMake version
cmake_minimum_required(VERSION 3.21)

# 2. Define the project name, version, and language (CXX = C++, C = C)
project(Raytracer VERSION 1.0 LANGUAGES CXX)

# 3. Set the C++ standard (optional, recommmended)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 4. Define the executable target and its source files
add_executable(Raytracer src/main.cpp)

# Generate the build system in a new build folder 
# cmake -S . -B build

# Compile your C++ code into an executable
# cmake --build build