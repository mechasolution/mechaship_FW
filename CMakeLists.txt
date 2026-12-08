# Generated Cmake Pico project file

cmake_minimum_required(VERSION 3.13)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

option(MECHASHIP_TEST_HELD_POWER_SWITCH "Ignore a held power switch during bench tests" OFF)
option(MECHASHIP_ESC_PROTECTION "Hold actuator outputs at zero during ESC startup" OFF)
option(MECHASHIP_SERVO_REVERSE "Reverse the steering servo direction" OFF)

# Initialise pico_sdk from installed location
# (note this can come from environment, CMake cache etc)

# == DO NOT EDIT THE FOLLOWING LINES for the Raspberry Pi Pico VS Code Extension to work ==
if(WIN32)
    set(USERHOME $ENV{USERPROFILE})
else()
    set(USERHOME $ENV{HOME})
endif()

set(sdkVersion 2.1.1)
set(toolchainVersion 14_2_Rel1)
set(picotoolVersion 2.1.1)
set(picoVscode ${USERHOME}/.pico-sdk/cmake/pico-vscode.cmake)

if(EXISTS ${picoVscode})
    include(${picoVscode})
endif()

# ====================================================================================
set(PICO_BOARD_HEADER_DIRS ${CMAKE_CURRENT_LIST_DIR}/include)
SET(PICO_BOARD mechaship_rev_2.0 CACHE STRING "Board type")
SET(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -ffunction-sections -fdata-sections")
SET(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -ffunction-sections -fdata-sections")

# Pull in Raspberry Pi Pico SDK (must be before project)
include(pico_sdk_import.cmake)
include(FreeRTOS_Kernel_import.cmake)
include(nanopb_import.cmake)

project(mechaship_fw C CXX ASM)

# Initialise the Raspberry Pi Pico SDK
pico_sdk_init()
link_directories(lib/libmicroros)

# SRC
add_subdirectory(src)

if(MECHASHIP_TEST_HELD_POWER_SWITCH)
    target_compile_definitions(mechaship_fw PRIVATE MECHASHIP_TEST_HELD_POWER_SWITCH=1)
endif()

if(MECHASHIP_ESC_PROTECTION)
    target_compile_definitions(mechaship_fw PRIVATE MECHASHIP_ESC_PROTECTION=1)
endif()

if(MECHASHIP_SERVO_REVERSE)
    target_compile_definitions(mechaship_fw PRIVATE MECHASHIP_SERVO_REVERSE=1)
endif()

pico_set_program_name(mechaship_fw "mechaship_fw")
pico_set_program_version(mechaship_fw "0.1")

pico_enable_stdio_usb(mechaship_fw 0)
pico_enable_stdio_uart(mechaship_fw 0)
