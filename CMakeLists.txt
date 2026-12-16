cmake_minimum_required(VERSION 3.16)

project(MachineCoordinator LANGUAGES CXX)

include(CTest)

add_library(machine_coordinator
    src/MachineCoordinator.cpp
)
add_library(MachineCoordinator::machine_coordinator ALIAS machine_coordinator)

target_include_directories(machine_coordinator PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:include>
)
target_compile_features(machine_coordinator PUBLIC cxx_std_17)

option(BUILD_COORDINATED_EXAMPLE "Build the hardware-connected dispense application" OFF)
if(BUILD_COORDINATED_EXAMPLE)
    # Dependencies are downloaded automatically with FetchContent.
    # To use local checkouts instead, set ARDUINO_CONTROLLER_SOURCE_DIR,
    # MARLIN_CONTROLLER_SOURCE_DIR and/or EASY_MACHINE_LANGUAGE_SOURCE_DIR.
    # To pin a version, set the *_GIT_TAG variables to a branch, tag or commit hash.
    include(FetchContent)

    set(ARDUINO_CONTROLLER_SOURCE_DIR "" CACHE PATH
        "Use this local ArduinoController checkout instead of downloading it")
    set(ARDUINO_CONTROLLER_GIT_REPOSITORY
        "https://github.com/Yukinari-Shibusawa/ArduinoController.git" CACHE STRING
        "Git repository to download ArduinoController from")
    set(ARDUINO_CONTROLLER_GIT_TAG "main" CACHE STRING
        "Branch, tag or commit of ArduinoController to download")
    if(ARDUINO_CONTROLLER_SOURCE_DIR)
        if(NOT EXISTS "${ARDUINO_CONTROLLER_SOURCE_DIR}/CMakeLists.txt")
            message(FATAL_ERROR
                "ArduinoController was not found at '${ARDUINO_CONTROLLER_SOURCE_DIR}'.")
        endif()
        add_subdirectory("${ARDUINO_CONTROLLER_SOURCE_DIR}"
                         "${CMAKE_CURRENT_BINARY_DIR}/arduino_controller-local")
        set(ARDUINO_CONTROLLER_DIR_RESOLVED "${ARDUINO_CONTROLLER_SOURCE_DIR}")
    else()
        FetchContent_Declare(arduino_controller
            GIT_REPOSITORY "${ARDUINO_CONTROLLER_GIT_REPOSITORY}"
            GIT_TAG        "${ARDUINO_CONTROLLER_GIT_TAG}"
        )
        FetchContent_MakeAvailable(arduino_controller)
        set(ARDUINO_CONTROLLER_DIR_RESOLVED "${arduino_controller_SOURCE_DIR}")
    endif()

    set(MARLIN_CONTROLLER_SOURCE_DIR "" CACHE PATH
        "Use this local MarlinController checkout instead of downloading it")
    set(MARLIN_CONTROLLER_GIT_REPOSITORY
        "https://github.com/Yukinari-Shibusawa/MarlinController.git" CACHE STRING
        "Git repository to download MarlinController from")
    set(MARLIN_CONTROLLER_GIT_TAG "main" CACHE STRING
        "Branch, tag or commit of MarlinController to download")
    if(MARLIN_CONTROLLER_SOURCE_DIR)
        if(NOT EXISTS "${MARLIN_CONTROLLER_SOURCE_DIR}/CMakeLists.txt")
            message(FATAL_ERROR
                "MarlinController was not found at '${MARLIN_CONTROLLER_SOURCE_DIR}'.")
        endif()
        add_subdirectory("${MARLIN_CONTROLLER_SOURCE_DIR}"
                         "${CMAKE_CURRENT_BINARY_DIR}/marlin_controller-local")
        set(MARLIN_CONTROLLER_DIR_RESOLVED "${MARLIN_CONTROLLER_SOURCE_DIR}")
    else()
        FetchContent_Declare(marlin_controller
            GIT_REPOSITORY "${MARLIN_CONTROLLER_GIT_REPOSITORY}"
            GIT_TAG        "${MARLIN_CONTROLLER_GIT_TAG}"
        )
        FetchContent_MakeAvailable(marlin_controller)
        set(MARLIN_CONTROLLER_DIR_RESOLVED "${marlin_controller_SOURCE_DIR}")
    endif()

    set(EASY_MACHINE_LANGUAGE_SOURCE_DIR "" CACHE PATH
        "Use this local EasyMachineLanguage checkout instead of downloading it")
    set(EASY_MACHINE_LANGUAGE_GIT_REPOSITORY
        "https://github.com/Yukinari-Shibusawa/EasyMachineLanguage.git" CACHE STRING
        "Git repository to download EasyMachineLanguage from")
    set(EASY_MACHINE_LANGUAGE_GIT_TAG "main" CACHE STRING
        "Branch, tag or commit of EasyMachineLanguage to download")
    if(EASY_MACHINE_LANGUAGE_SOURCE_DIR)
        if(NOT EXISTS "${EASY_MACHINE_LANGUAGE_SOURCE_DIR}/CMakeLists.txt")
            message(FATAL_ERROR
                "EasyMachineLanguage was not found at '${EASY_MACHINE_LANGUAGE_SOURCE_DIR}'.")
        endif()
        add_subdirectory("${EASY_MACHINE_LANGUAGE_SOURCE_DIR}"
                         "${CMAKE_CURRENT_BINARY_DIR}/easy_machine_language-local")
        set(EASY_MACHINE_LANGUAGE_DIR_RESOLVED "${EASY_MACHINE_LANGUAGE_SOURCE_DIR}")
    else()
        FetchContent_Declare(easy_machine_language
            GIT_REPOSITORY "${EASY_MACHINE_LANGUAGE_GIT_REPOSITORY}"
            GIT_TAG        "${EASY_MACHINE_LANGUAGE_GIT_TAG}"
        )
        FetchContent_MakeAvailable(easy_machine_language)
        set(EASY_MACHINE_LANGUAGE_DIR_RESOLVED "${easy_machine_language_SOURCE_DIR}")
    endif()

    add_executable(machine_coordinator_run examples/RunEmlProgram.cpp)
    target_link_libraries(machine_coordinator_run PRIVATE
        MachineCoordinator::machine_coordinator
        ArduinoController::arduino_controller
        marlincontroller
        EasyMachineLanguage::easy_machine_language
    )

    set(ARDUINO_CLI_EXECUTABLE "arduino-cli" CACHE FILEPATH
        "Path to Arduino CLI")
    set(ARDUINO_FQBN "arduino:renesas_uno:minima" CACHE STRING
        "Arduino board FQBN for the ArduinoController firmware")
    set(ARDUINO_UPLOAD_PORT "" CACHE STRING
        "Serial port used by the explicit upload_arduino_firmware target")

    add_custom_target(arduino_firmware
        COMMAND "${ARDUINO_CLI_EXECUTABLE}" compile
                --fqbn "${ARDUINO_FQBN}"
                "${ARDUINO_CONTROLLER_DIR_RESOLVED}/firmware/ArduinoController"
        COMMENT "Compiling ArduinoController firmware for ${ARDUINO_FQBN}"
        VERBATIM
    )

    if(ARDUINO_UPLOAD_PORT)
        add_custom_target(upload_arduino_firmware
            COMMAND "${ARDUINO_CLI_EXECUTABLE}" compile --upload
                    --fqbn "${ARDUINO_FQBN}"
                    --port "${ARDUINO_UPLOAD_PORT}"
                    "${ARDUINO_CONTROLLER_DIR_RESOLVED}/firmware/ArduinoController"
            COMMENT "Uploading ArduinoController firmware to ${ARDUINO_UPLOAD_PORT}"
            VERBATIM
        )
    else()
        add_custom_target(upload_arduino_firmware
            COMMAND "${CMAKE_COMMAND}" -E echo
                    "Set -DARDUINO_UPLOAD_PORT=/dev/ttyACM0 to enable this explicit upload target"
            COMMAND "${CMAKE_COMMAND}" -E false
            VERBATIM
        )
    endif()
endif()

if(BUILD_TESTING)
    find_package(Threads REQUIRED)
    add_executable(machine_coordinator_tests tests/MachineCoordinatorTests.cpp)
    target_link_libraries(machine_coordinator_tests PRIVATE
        MachineCoordinator::machine_coordinator
        Threads::Threads
    )
    add_test(NAME machine_coordinator_tests COMMAND machine_coordinator_tests)
endif()

include(GNUInstallDirs)
install(TARGETS machine_coordinator
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
)
install(DIRECTORY include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
