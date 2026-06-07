cmake_minimum_required(VERSION 3.10)
project(my_first_cmake_project VERSION 1.0)

set(CMAKE_CXX_STANDART 11)
set(CMAKE_CXX_STANDART_REQUIRED ON)

add_executable(my_first_cmake_program main.cpp)