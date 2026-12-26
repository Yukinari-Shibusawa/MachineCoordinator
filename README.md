# MachineCoordinator

**English** | [日本語](README.ja.md)

[![CI](https://github.com/Yukinari-Shibusawa/MachineCoordinator/actions/workflows/ci.yml/badge.svg)](https://github.com/Yukinari-Shibusawa/MachineCoordinator/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) ![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C.svg)

## Demo

[![Demo: automatic water dispenser converted from a 3D printer](https://img.youtube.com/vi/6bAElQh5MVo/hqdefault.jpg)](https://www.youtube.com/watch?v=6bAElQh5MVo)

Prototype automatic water dispenser converted from a 3D printer, built with MachineCoordinator, ArduinoController, MarlinController and EasyMachineLanguage ([watch on YouTube](https://www.youtube.com/watch?v=6bAElQh5MVo)).

## Overview

A C++17 orchestration helper library for combining independent device libraries, such as Arduino GPIO output and XYZ
motion. It does not depend on ArduinoController, MarlinController, BeltConveyorController or EasyMachineLanguage.

## Current coordination model

`runWithOutputs()` turns on the specified Arduino outputs **before the motion**, runs the synchronous motion you pass in,
and stops the Arduino outputs on both success and exception. If you pass MarlinController's synchronous `moveTo()`, the
outputs stay on during the XYZ move. To turn an output on after a move, use `runOutputAfterMotion()`.

```cpp
#include "GpioController.hpp"
#include "MarlinTransport.hpp"
#include "MachineCoordinator.hpp"
#include "MotionController.hpp"

// Create/connect the controllers and verify motion limits before this sequence.
machine::MachineCoordinator coordinator(
    [&arduino](const std::string& name, int value) {
        arduino.setOutput(name, value);
    },
    [&arduino] {
        arduino.stopAll();
    });

coordinator.runWithOutputs({{"indicator", 1}}, [&] {
    xyz.moveTo({100.0, 50.0, 20.0}, 600.0);
});
```

## Running a pump after a move completes

`runOutputAfterMotion()` waits for the synchronous motion to finish, turns on the Arduino output, and stops all outputs
after the specified time. Because of OS scheduling, the output may stay on slightly longer than specified.
If the move fails, it does not turn on the pump and tries to stop the outputs. If turning the output on fails, it also
tries to stop.

```cpp
coordinator.runOutputAfterMotion(
    {"pump_driver", 1}, std::chrono::seconds(5), [&xyz] {
        xyz.moveTo(motion::Axis::X, 110.0, 600.0);
    });
```

This example moves the X axis to the 110 mm coordinate and, after it arrives, sets the pump's DIGITAL output HIGH for
5 seconds. MarlinController's position must be known, and its travel range and speed limits must already be set for the
real machine. Time alone does not guarantee the amount of water. Measure and calibrate the delivered volume for each pump
and its piping. Use a suitable external driver for Arduino outputs.

Link the independent libraries from the consuming CMake project:

```cmake
add_subdirectory(/path/to/ArduinoController arduino-controller-build)
add_subdirectory(/path/to/MarlinController marlin-controller-build)
add_subdirectory(/path/to/MachineCoordinator machine-coordinator-build)

target_link_libraries(my_app PRIVATE
    ArduinoController::arduino_controller
    marlincontroller
    MachineCoordinator::machine_coordinator
)
```

Each device API checks its start and completion responses synchronously. The Arduino output is physically on at the same
time as the XYZ motion, but the XYZ API itself is synchronous. `interruptOutputs()` sets the Arduino outputs LOW, but it
does not stop an XYZ move in progress. The current MarlinController API does not guarantee safe interruption during a
move, so provide a separate emergency stop circuit for the machine.

At this stage the library does not include a general-purpose sequencer that starts, joins or cancels several motion tasks
at once. It will be added to this project once the required devices and cancellation contract are clear.

## Application for real hardware

With `BUILD_COORDINATED_EXAMPLE=ON`, [ArduinoController](https://github.com/Yukinari-Shibusawa/ArduinoController),
[MarlinController](https://github.com/Yukinari-Shibusawa/MarlinController) and
[EasyMachineLanguage](https://github.com/Yukinari-Shibusawa/EasyMachineLanguage) are built as well, producing
`machine_coordinator_run`, which runs ASM-format motion programs on real hardware.
These dependencies are fetched from GitHub automatically at CMake configuration (the first time requires internet
access), so you do not need to clone them first.

```sh
cmake -S . -B build -DBUILD_COORDINATED_EXAMPLE=ON
cmake --build build --target machine_coordinator_run
```

`make build` compiles the integrated application, the ArduinoController/MarlinController/EasyMachineLanguage libraries,
and the Arduino firmware for the UNO R4 Minima.
Compiling the firmware requires the [Arduino CLI](https://arduino.github.io/arduino-cli/). It is detected automatically on
`PATH` or at `$HOME/.local/bin/arduino-cli`. If it is elsewhere, specify it as in
`make build ARDUINO_CLI_EXECUTABLE=/path/to/arduino-cli`.

```sh
make build
```

To build and test only the application without the Arduino CLI, use `make test`.

To use local checkouts, set the CMake variables `ARDUINO_CONTROLLER_SOURCE_DIR`, `MARLIN_CONTROLLER_SOURCE_DIR` and
`EASY_MACHINE_LANGUAGE_SOURCE_DIR` to their paths.
To pin the fetched versions, set `ARDUINO_CONTROLLER_GIT_TAG`, `MARLIN_CONTROLLER_GIT_TAG` and
`EASY_MACHINE_LANGUAGE_GIT_TAG` to a branch, tag or commit (the default is `main`).

Upload the ArduinoController firmware, and register `pump_driver DIGITAL <pin number>` in the Arduino configuration.
Copy the configuration template, then edit the Marlin/Arduino ports and the safety limits of the real machine.
You also need a separate Arduino configuration file (`arduino-controller.conf`). Its template is
`arduino-controller.conf.example` in the
[ArduinoController](https://github.com/Yukinari-Shibusawa/ArduinoController) repository.
Relative paths in a configuration file are resolved from the directory that contains that file.
By default, `arduino_config` in `machine-coordinator.conf` points to `../ArduinoController/arduino-controller.conf`, at the
same level as MachineCoordinator. If you keep ArduinoController elsewhere, or put the configuration file in this
directory, change the `arduino_config` path.

```sh
cp machine-coordinator.conf.example machine-coordinator.conf
# Example when ArduinoController is cloned next to MachineCoordinator:
cp ../ArduinoController/arduino-controller.conf.example \
   ../ArduinoController/arduino-controller.conf
# Edit machine-coordinator.conf and arduino-controller.conf
```

After building, run this short command in the MachineCoordinator directory.

```sh
./build/machine_coordinator_run
```

Specify a path with `--config` only if you use a file other than the default `machine-coordinator.conf`.

```sh
./build/machine_coordinator_run --config /path/to/machine-coordinator.conf
```

Marlin and the Arduino use separate USB serial ports. Right after startup, the application reads the configuration files
and the whole ASM program and, assuming the origin (X/Y/Z=0), first validates limits such as axis range, feed rate, travel
distance and duration.
If this pre-validation fails, it does not connect to the Arduino or Marlin, and does not home.
Only if validation passes does it set the Arduino outputs LOW and, through interactive confirmation, ask whether to home.
If you enter `y` or `Y` at the first `[y/N]`, it sends `G28` to Marlin to home all XYZ axes, then confirms that the current
position is X=0/Y=0/Z=0.
With `n`, Enter or any other input, it skips homing and reads the current position from Marlin.
When homing is skipped, it asks whether the displayed coordinates match the real machine position.
If you choose `N` or press Enter, you can enter `X Y Z` coordinates measured with the machine stopped.
The coordinates you enter cause no motion. They update Marlin's logical coordinates with `G92`.
For this reason, enter corrected values only when you have been able to confirm the physical position.
In either case, the ASM is validated again from the confirmed start position, and then a second `[y/N]` asks you to
confirm execution.
So even if you choose `N` at the homing prompt, you still go on to the execution prompt.
If you skip homing, the coordinates reported by Marlin do not guarantee the machine's physical position or origin.
If you cannot confirm the exact real position, do not guess and enter coordinates. Choose `N` at the execution prompt.
Homing moves the machine, so keep its range of motion clear and the emergency stop within immediate reach.
If homing times out or fails, the program is not run, and a stop request with `M410` is attempted.
A stop response does not guarantee a physical stop, so if motion continues, use the independent emergency stop.

The travel ranges and speeds in the configuration file are template examples, not defaults verified on a real machine.
Always edit them to match your machine's specifications. The configuration file is read at run time, so you do not need
to rebuild after editing it.

The application validates the whole ASM program in advance. It checks axis range, the distance, speed and duration of
each move, DIGITAL output names and pump time, and does not run a program that fails validation.
It does not limit the total travel distance of the whole program.
DISPENSE is limited to 30 seconds per command, and to 60 seconds and 12 commands in total. A program whose conditional
branches end at different coordinates is also rejected.

ASM files use the `.asm` extension. The control syntax (`FOR` / `IF` / `ELSE` / `END`) and move commands use the same
format as [BeltConveyorController's ASM (Japanese)](https://github.com/Yukinari-Shibusawa/BeltConveyorController/blob/main/docs/USAGE.md).
Write a move as `<belt name> X<mm> [Y<mm>] [Z<mm>] [F<mm/min>]`.
The belt name is `belt_name` in the configuration (`A` if omitted). If F is omitted, `max_feedrate_mm_min` is used.
Several axes on one line are an interpolated simultaneous move.
`ASSERT <belt name>.<X|Y|Z> <comparison> <number>` and `DISPENSE` are specific to MachineCoordinator.
Example:

```text
ASSERT A.X == 0
A X110 F600
DISPENSE pump_driver 5000
A X0 F600
```

The included [fill-one-cup.asm](programs/fill-one-cup.asm) starts at X=0, moves to X=110 mm at 600 mm/min, sets
`pump_driver` HIGH for 5 seconds after the move completes, and finally returns to X=0.
Keep each move within `max_move_mm` and the feed rate within `max_feedrate_mm_min`.
The target of each axis must be within that axis's limit. This sample requires X=0 at the start.
Use a suitable external driver for the pump, and check the wiring, water volume and stopped state first without
connecting the load.
Compiling the firmware for the Arduino UNO R4 Minima has been verified, but uploading it to a board and operating real
hardware, including the pump, have not.
An emergency stop during a Marlin move is not guaranteed, so use an independent emergency stop circuit.

### Uploading the firmware to the UNO R4 Minima

`make build` / `cmake --build` on the PC compiles the UNO R4 firmware but does not write it to the real board.
Uploading rewrites the board connected over USB. To avoid writing to the wrong port or causing unexpected load
operation, it is a separate, explicit target. Before uploading, disconnect the pump and external driver, and close any
other serial monitor. First check the board and port.

```sh
$HOME/.local/bin/arduino-cli board list
```

If the UNO R4 Minima appears at `/dev/ttyACM0`, upload with the following command.
Use the port that `board list` actually shows.

```sh
make upload-arduino \
  ARDUINO_FQBN=arduino:renesas_uno:minima \
  ARDUINO_UPLOAD_PORT=/dev/ttyACM0
```

To do the same directly from CMake:

```sh
cmake -S . -B build -DBUILD_COORDINATED_EXAMPLE=ON \
  -DARDUINO_CLI_EXECUTABLE="$HOME/.local/bin/arduino-cli" \
  -DARDUINO_FQBN=arduino:renesas_uno:minima \
  -DARDUINO_UPLOAD_PORT=/dev/ttyACM0
cmake --build build --target upload_arduino_firmware
```

The normal `make build` and the default CMake build never run this upload target.
The FQBN for the UNO R4 Minima is `arduino:renesas_uno:minima`.

### ASM commands

```text
ASSERT A.X == 0
A X110 F600
DISPENSE pump_driver 5000
A X0 F600
```

- `ASSERT A.X == 0`: checks that X=0 at the start (`A` is the configured `belt_name`)
- `<belt name> X<mm> [Y<mm>] [Z<mm>] [F<mm/min>]`: synchronous move in the same format as the ASM. If F is omitted, the configured `max_feedrate_mm_min` is used
- `DISPENSE <DIGITAL output name> <time in ms>`: sets the output HIGH, then stops all outputs (LOW) after the specified time
- `WAIT <time in ms>`: waits (up to 60 seconds)
- `FOR` / `IF` / `ELSE` / `END`: EasyMachineLanguage loop and conditional syntax
- `IF` conditions use the same `A.X` form as the ASM (for example `IF A.X >= 110`). The older `position.x` form also works

For details of the control syntax, see the
[EasyMachineLanguage usage guide (Japanese)](https://github.com/Yukinari-Shibusawa/EasyMachineLanguage/blob/main/docs/USAGE.md).

## Build and test

```sh
make test    # Library tests (no Arduino CLI required)
make build   # Compile the integrated app and Arduino firmware (Arduino CLI required)
```

The tests use callbacks and serial pseudo-terminals and do not operate real hardware. You can also check the build of the
integrated application as follows (no Arduino CLI required).

```sh
cmake -S . -B build -DBUILD_COORDINATED_EXAMPLE=ON
cmake --build build
```

Building does not verify the connection to, or physical operation of, real hardware.

## Related projects

These libraries can be used on their own or together:

| Repository | Role |
|---|---|
| [ArduinoController](https://github.com/Yukinari-Shibusawa/ArduinoController) | Arduino Uno GPIO output (digital, PWM, servo) over USB serial |
| [MarlinController](https://github.com/Yukinari-Shibusawa/MarlinController) | XYZ motion through Marlin firmware G-code |
| [BeltConveyorController](https://github.com/Yukinari-Shibusawa/BeltConveyorController) | Belt conveyor registration and motion sequences |
| [EasyMachineLanguage](https://github.com/Yukinari-Shibusawa/EasyMachineLanguage) | Small FOR/IF control language for machine programs |
| **MachineCoordinator** (this repo) | Combines the libraries above into one machine |

## License and disclaimer

Released under the [MIT License](LICENSE). You are free to copy, modify, redistribute and use it commercially.

This software is provided "AS IS", without warranty of any kind, including any warranty of operation, safety or
fitness for a particular purpose. **You use it entirely at your own risk.**
The author is not liable for any damage arising from the use of, or inability to use, this software (including
equipment damage, injury, fire, data loss and damage to third parties).

Before running real hardware such as motors or pumps, check the range of motion, wiring, power supply and emergency
stop yourself. Start with slow, small movements in an environment where no person or property can be harmed.
