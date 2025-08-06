# Copyright (c) 2021 HPMicro
# SPDX-License-Identifier: BSD-3-Clause

cmake_minimum_required(VERSION 3.13)

if(NOT DEFINED UROS_APP)
    message(FATAL_ERROR "The CMake varible UROS_APP was not set!")
endif()

include(ExternalProject)

set(CONFIG_FREERTOS 1)
set(CONFIG_FREERTOS_HEAP custom)

find_package(hpm-sdk REQUIRED HINTS $ENV{HPM_SDK_BASE})

sdk_compile_definitions(-D__freertos_irq_stack_top=_stack)
sdk_compile_definitions(-DCONFIG_FREERTOS=1)
sdk_compile_definitions(-DUSE_NONVECTOR_MODE=1)
sdk_compile_definitions(-DDISABLE_IRQ_PREEMPTIVE=1)

set(EXTENSIONS_DIR ${CMAKE_BINARY_DIR}/..)
set(UROS_DIR       ${CMAKE_BINARY_DIR}/../../../mcu_ws)

set(MICROROS_INCLUDE_DIR ${UROS_DIR}/install/include)
set(MICROROS_PREFIX ${CMAKE_BINARY_DIR}/libmicroros-prefix)

if(CMAKE_GENERATOR STREQUAL "Unix Makefiles")
set(submake "$(MAKE)")
else()
set(submake "make")
endif()

ExternalProject_Add(libmicroros
    PREFIX     ${MICROROS_PREFIX}
    SOURCE_DIR ${UROS_DIR}
    BINARY_DIR ${EXTENSIONS_DIR}
    CONFIGURE_COMMAND ""
    BUILD_COMMAND
        ${submake} -f libmicroros.mk
            CC=${CMAKE_C_COMPILER}
            AR=${CMAKE_AR}
            CFLAGS=${CMAKE_C_FLAGS}
            CXX=${CMAKE_CXX_COMPILER}
            CXXFLAGS=${CMAKE_CXX_FLAGS}
            INCLUDE_PATH=${M_INCLUDE}
            APP_META=${UROS_APP_FOLDER}/app-colcon.meta
    INSTALL_COMMAND ""
    BUILD_BYPRODUCTS ${CMAKE_BINARY_DIR}/libmicroros.a
    )

file(MAKE_DIRECTORY ${MICROROS_INCLUDE_DIR})

add_library(microros STATIC IMPORTED GLOBAL)
add_dependencies(microros libmicroros)
target_link_libraries(microros INTERFACE c)
# sdk_inc(${MICROROS_INCLUDE_DIR})

set_target_properties(microros PROPERTIES IMPORTED_LOCATION             ${CMAKE_BINARY_DIR}/libmicroros.a)
# set_target_properties(microros PROPERTIES INTERFACE_INCLUDE_DIRECTORIES ${MICROROS_INCLUDE_DIR})

execute_process(
    COMMAND
        make -f libmicroros.mk get_package_names
    WORKING_DIRECTORY
        ${EXTENSIONS_DIR}
    OUTPUT_VARIABLE
        INCLUDE_ROS2_PACKAGES
    )

foreach(pkg ${INCLUDE_ROS2_PACKAGES})
    file(MAKE_DIRECTORY ${MICROROS_INCLUDE_DIR}/${pkg})
endforeach()

set(INCLUDE_ROOT "${MICROROS_INCLUDE_DIR}")
sdk_inc(${INCLUDE_ROOT})
file(GLOB subdir_entries LIST_DIRECTORIES true "${INCLUDE_ROOT}/*")
foreach(entry IN LISTS subdir_entries)
    string(STRIP "${entry}" entry_stripped)
    if(IS_DIRECTORY "${entry_stripped}")
        sdk_inc(${entry_stripped})
    endif()
endforeach()

set_directory_properties( PROPERTIES ADDITIONAL_MAKE_CLEAN_FILES
    "${UROS_DIR}/install;${UROS_DIR}/build;${UROS_DIR}/log" )

add_dependencies(app microros)
add_dependencies(${HPM_SDK_LIB} microros)
target_include_directories(${HPM_SDK_LIB} PUBLIC microros)
target_link_libraries(${HPM_SDK_LIB} PUBLIC microros)

project(${UROS_APP})
# sdk_link_libraries(${CMAKE_BINARY_DIR}/libmicroros.a)

sdk_inc(inc)
sdk_inc(${UROS_APP_FOLDER})

file(GLOB_RECURSE MIRCO_ROS_SRC ${CMAKE_CURRENT_SOURCE_DIR}/src/*.c)
sdk_src(${MIRCO_ROS_SRC})

file(GLOB SRCS ${UROS_APP_FOLDER}/*.c*)
sdk_app_src(${SRCS})

sdk_inc(${CMAKE_CURRENT_SOURCE_DIR}/lib/FreeRTOS-Plus-POSIX/include)
sdk_inc(${CMAKE_CURRENT_SOURCE_DIR}/lib/FreeRTOS-Plus-POSIX/include/portable)
sdk_inc(${CMAKE_CURRENT_SOURCE_DIR}/lib/FreeRTOS-Plus-POSIX/include/portable/empty_portable)
sdk_inc(${CMAKE_CURRENT_SOURCE_DIR}/lib/include)
sdk_inc(${CMAKE_CURRENT_SOURCE_DIR}/lib/include/private)
# sdk_inc(${CMAKE_CURRENT_SOURCE_DIR}/lib/include/FreeRTOS_POSIX)
# sdk_inc(${CMAKE_CURRENT_SOURCE_DIR}/lib/include/FreeRTOS_POSIX/sys)
sdk_src(lib/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_utils.c)
sdk_src(lib/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_clock.c)
sdk_src(lib/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_sched.c)
sdk_src(lib/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_unistd.c)
sdk_src(lib/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_pthread.c)
