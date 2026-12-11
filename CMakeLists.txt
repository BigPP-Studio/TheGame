cmake_minimum_required(VERSION 3.24)
project(thegame CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

include(FetchContent)
FetchContent_Declare(SDL3
    GIT_REPOSITORY https://github.com/libsdl-org/SDL.git
    GIT_TAG release-3.4.22
    FIND_PACKAGE_ARGS 3.4.0 CONFIG)
FetchContent_MakeAvailable(SDL3)

file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS src/*.cpp)
add_executable(thegame ${SOURCES})
target_link_libraries(thegame PRIVATE SDL3::SDL3)

if(WIN32)
  add_custom_command(TARGET thegame POST_BUILD
      COMMAND ${CMAKE_COMMAND} -E copy_if_different
              $<TARGET_FILE:SDL3::SDL3> $<TARGET_FILE_DIR:thegame>)
endif()