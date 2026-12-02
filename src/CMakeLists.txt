cmake_minimum_required(VERSION 3.16)
project(jpeg-codec LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(jpeg-codec
    "main.cpp"
    "Jpeg.cpp"
    "Jpeg.h"
    "File_reader.h"
    "Coefficients.h"
)