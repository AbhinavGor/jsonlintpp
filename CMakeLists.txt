cmake_minimum_required(VERSION 3.23)

project(jsonlintpp VERSION 0.1.0 LANGUAGES CXX)

# Define the library target (with its headers and sources)
add_library(jsonlint
    src/jsonlintpp.cpp
)
target_sources(jsonlint
PUBLIC
    FILE_SET HEADERS
    TYPE HEADERS
    BASE_DIRS include
    FILES
        include/jsonlintpp.h
)
target_include_directories(jsonlint PUBLIC include)

# Define the executable and link it to the library
add_executable(jsonlintpp src/main.cpp)
target_link_libraries(jsonlintpp PRIVATE jsonlint)
