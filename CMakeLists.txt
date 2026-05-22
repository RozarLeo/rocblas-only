# Copyright Advanced Micro Devices, Inc., or its affiliates.
# SPDX-License-Identifier: MIT

cmake_minimum_required(VERSION 3.24.4)
project(rocm-libraries LANGUAGES CXX)

option(ROCM_LIBS_SUPERBUILD "Compatibility option for the original rocm-libraries superbuild" ON)

set(ROCM_LIBS_ENABLE_COMPONENTS "rocblas"
    CACHE STRING "Semicolon-separated list of components to build. This trimmed checkout supports only 'rocblas' or 'all'."
)

if("all" IN_LIST ROCM_LIBS_ENABLE_COMPONENTS)
    set(ROCM_LIBS_ENABLE_COMPONENTS rocblas)
endif()

foreach(component IN LISTS ROCM_LIBS_ENABLE_COMPONENTS)
    if(NOT component STREQUAL "rocblas")
        message(FATAL_ERROR
            "This trimmed checkout only contains rocBLAS. "
            "Unsupported component requested: ${component}"
        )
    endif()
endforeach()

include(CheckLanguage)
check_language(Fortran)
if(CMAKE_Fortran_COMPILER)
    enable_language(Fortran)
else()
    message(STATUS "Fortran compiler not found - rocBLAS Fortran clients disabled")
    set(BUILD_FORTRAN_CLIENTS OFF
        CACHE BOOL "Build rocBLAS clients requiring Fortran capabilities" FORCE
    )
endif()

set(ROCM_LIBRARIES_ROOT "${CMAKE_CURRENT_SOURCE_DIR}"
    CACHE PATH "Path to the trimmed rocm-libraries root" FORCE
)

message(STATUS "Configuring trimmed rocm-libraries checkout: rocblas")
add_subdirectory(projects/rocblas)
