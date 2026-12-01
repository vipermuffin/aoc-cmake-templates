cmake_minimum_required(VERSION 3.20...4.4)

#define variables and project name
include(CMakeVars.txt)
set (NAMESPACE "Aoc${DAY_PREFIX}")
set (INPUT_FILE_NAME "${DAY_PREFIX}.txt")
set (CONFIG_HEADER_NAME "${DAY_PREFIX}.h")
set (PROJECT_NAME "${YEAR}_AoC_VM_${DAY_PREFIX}")
set (CMAKE_CXX_STANDARD 20)
set (CMAKE_CXX_STANDARD_REQUIRED ON)
set (CMAKE_CXX_EXTENSIONS OFF)
project (${PROJECT_NAME})
string(TIMESTAMP TODAY "%m/%d/%Y")
set(THREADS_PREFER_PTHREAD_FLAG ON)
find_package(Threads REQUIRED)

# Default to an optimized build with debug info for single-config generators
# (Ninja, Makefiles) unless the user or a master project chose one.
get_property(AOC_IS_MULTI_CONFIG GLOBAL PROPERTY GENERATOR_IS_MULTI_CONFIG)
if(NOT AOC_IS_MULTI_CONFIG AND NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE RelWithDebInfo CACHE STRING "Build type" FORCE)
endif()

# If you want your own include/ directory, set this, and then you can add
# target_include_directories(<target> PRIVATE ${COMMON_INCLUDES}) below.
# set(COMMON_INCLUDES ${PROJECT_SOURCE_DIR}/include)

#Create sources and add them to the project source list
set (SOURCES "${DAY_PREFIX}_main.cxx" "${DAY_PREFIX}.cxx")
set (LIBRARY_SOURCES "${DAY_PREFIX}.cxx" "${PROJECT_SOURCE_DIR}/../lib/AoCUtils.cxx")
if(USEMD5)
    list(APPEND LIBRARY_SOURCES "${PROJECT_SOURCE_DIR}/../lib/md5.cpp")
endif()
add_library("${PROJECT_NAME}_lib" ${LIBRARY_SOURCES} )
target_include_directories("${PROJECT_NAME}_lib" PUBLIC "${PROJECT_SOURCE_DIR}/../lib/")
# The program and the tests read the puzzle input straight from the source
# directory, so they work from any working directory with no copy step.
target_compile_definitions("${PROJECT_NAME}_lib" PUBLIC
    "AOC_INPUT_FILE=\"${CMAKE_CURRENT_SOURCE_DIR}/${INPUT_FILE_NAME}\"")

#additional configuration for IDEs (XCode)
set_source_files_properties(${CONFIG_HEADER_NAME} PROPERTIES HEADER_FILE_ONLY TRUE)
set_source_files_properties("${PROJECT_SOURCE_DIR}/../lib/AoCUtils.h" PROPERTIES HEADER_FILE_ONLY TRUE)
list(APPEND SOURCES ${CONFIG_HEADER_NAME} "${PROJECT_SOURCE_DIR}/../lib/AoCUtils.h")
# Only list the input if it has been downloaded; a missing source file fails generation.
if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/${INPUT_FILE_NAME}")
    set_source_files_properties(${INPUT_FILE_NAME} PROPERTIES HEADER_FILE_ONLY TRUE)
    list(APPEND SOURCES ${INPUT_FILE_NAME})
endif()
if(USEMD5)
    set_source_files_properties("${PROJECT_SOURCE_DIR}/../lib/md5.hpp" PROPERTIES HEADER_FILE_ONLY TRUE)
    list(APPEND SOURCES "${PROJECT_SOURCE_DIR}/../lib/md5.hpp")
endif()

#Setup Executable
add_executable (${PROJECT_NAME} ${SOURCES})
target_link_libraries(${PROJECT_NAME} PRIVATE "${PROJECT_NAME}_lib" Threads::Threads)
if(MSVC)
    set_target_properties(${PROJECT_NAME} PROPERTIES LINK_FLAGS_RELEASE "/SUBSYSTEM:CONSOLE")
    set ( gtest_force_shared_crt ON CACHE BOOL "Always use msvcrt.dll" FORCE)
endif()

#Setup Unit Testing
if (skip_test)
    #We apparently don't want unit tests so just go ahead a not make them
else (skip_test)
    set(TEST_PROJ_NAME "${PROJECT_NAME}_Tests")

	# This adds another subdirectory, which has 'project(gtest)'. but only if not the master project
	if (MASTER_PROJECT)
	else()
	    add_subdirectory("${PROJECT_SOURCE_DIR}/../lib/gtest" ./gtest)
	endif (MASTER_PROJECT)
	enable_testing()

	##############
	# Unit Tests
	##############
	add_executable(runUnitTests${DAY_PREFIX} "${DAY_PREFIX}_tests.cxx")

	# Standard linking to gtest stuff (the gtest targets carry their include dirs).
	target_link_libraries(runUnitTests${DAY_PREFIX} PRIVATE gtest gtest_main)

	# Extra linking for the project.
	target_link_libraries(runUnitTests${DAY_PREFIX} PRIVATE "${PROJECT_NAME}_lib")

	# This is so you can do 'make test' to see all your tests run, instead of
	# manually running the executable runUnitTests to see those specific tests.
	add_test(NAME "${TEST_PROJ_NAME}" COMMAND runUnitTests${DAY_PREFIX})
endif()

# Warnings for the day's own targets only (not gtest). No -Werror.
set(AOC_DAY_TARGETS ${PROJECT_NAME} "${PROJECT_NAME}_lib")
if(TARGET runUnitTests${DAY_PREFIX})
    list(APPEND AOC_DAY_TARGETS runUnitTests${DAY_PREFIX})
endif()
foreach(aoc_target IN LISTS AOC_DAY_TARGETS)
    if(MSVC)
        target_compile_options(${aoc_target} PRIVATE /W4)
    else()
        target_compile_options(${aoc_target} PRIVATE -Wall -Wextra)
    endif()
endforeach()
