cmake_minimum_required(VERSION 3.31)

project(gimbal
    VERSION 0.1.0
    DESCRIPTION "RaspberryPi 4B gimbal"
    LANGUAGES C CXX)

# ---------------------------------------------------------------------------
# 全局约定：只设定语言标准等变量，所有编译/链接属性都通过 target_* 下发
# ---------------------------------------------------------------------------
set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
    set_property(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS
        Debug Release RelWithDebInfo MinSizeRel)
endif()

# ---------------------------------------------------------------------------
# 第三方依赖
# ---------------------------------------------------------------------------
set(ncnn_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../ncnn/build/install/lib/cmake/ncnn"
    CACHE PATH "Path to ncnn CMake config directory")


find_package(PkgConfig REQUIRED)
pkg_check_modules(GPIOD REQUIRED IMPORTED_TARGET libgpiod)
pkg_check_modules(GPIODXX QUIET IMPORTED_TARGET libgpiodcxx)

find_package(OpenCV REQUIRED COMPONENTS core imgproc imgcodecs videoio)
find_package(ncnn REQUIRED CONFIG)
find_package(Threads REQUIRED)


# add_library(gimbal_core STATIC
#     ${CMAKE_CURRENT_SOURCE_DIR}/app/src/*
# 	${CMAKE_CURRENT_SOURCE_DIR}/drivers/src/*
#     )

file(GLOB_RECURSE GIMBAL_CORE_SOURCES CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/app/src/*.c"
    "${CMAKE_CURRENT_SOURCE_DIR}/app/src/*.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/app/src/*.cc"
    "${CMAKE_CURRENT_SOURCE_DIR}/drivers/src/*.c"
    "${CMAKE_CURRENT_SOURCE_DIR}/drivers/src/*.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/drivers/src/*.cc"
)
	
# todo: libgpiod

add_library(gimbal_core STATIC
    ${GIMBAL_CORE_SOURCES}
)

target_include_directories(gimbal_core
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/app/inc
		${CMAKE_CURRENT_SOURCE_DIR}/drivers/inc
		)

target_link_libraries(gimbal_core
    PUBLIC
        PkgConfig::GPIOD
        $<$<BOOL:${GPIODXX_FOUND}>:PkgConfig::GPIODXX>

        opencv_core
        opencv_imgproc
        opencv_imgcodecs
        opencv_videoio
        ncnn
        Threads::Threads)

target_compile_options(gimbal_core
    PRIVATE
        $<$<CXX_COMPILER_ID:GNU,Clang>:-Wall;-Wextra;-Wpedantic>)

include(GNUInstallDirs)

add_subdirectory(main)
