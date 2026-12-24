# Repository Guidance for Agents and Later Chats

## Project and workflow

- This is an STM32F446RE firmware project for `SPI_Test`; keep STM32CubeIDE as the primary firmware test environment.
- The project contains both STM32CubeIDE Make/Debug content and CMake presets intended for VS Code/CMake Tools.
- Do not use the VS Code “C/C++: gcc build active file” task for firmware: it invokes host `/usr/bin/gcc` and compiles one file, which is not a valid STM32 project build.
- Prefer Cube bundle CMake/CMake Tools for VS Code builds, with the ARM `arm-none-eabi-*` toolchain and the project CMake presets.
- VS Code build/debug still requires correct Cube-bundle toolchain discovery, Ninja/CMake availability, and an STM32 launch configuration; CubeIDE `.launch` files are not directly VS Code `launch.json` files.
- Successful host or VS Code compilation is not sufficient; flash and test firmware on the STM32.

## CMake and VS Code state

- Root [CMakeLists.txt](CMakeLists.txt) and [CMakePresets.json](CMakePresets.json) define the CMake project and `Debug`/`Release` presets.
- [cmake/gcc-arm-none-eabi.cmake](cmake/gcc-arm-none-eabi.cmake) expects `arm-none-eabi-*` in the environment.
- [.vscode/tasks.json](.vscode/tasks.json) contains an incompatible host-GCC active-file task and should not be used for this project.
- [.vscode/settings.json](.vscode/settings.json) expects Cube bundle CMake/clangd integration.
- Verify real compiler/toolchain paths and flags against STM32CubeIDE before changing build configuration.

## ICM-20948/AK09916 state

- [Core/Inc/imu_bringup.h](Core/Inc/imu_bringup.h) has HAL declarations and an include guard.
- [Core/Src/imu_bringup.c](Core/Src/imu_bringup.c) currently receives a SPI handle and CS GPIO port/pin in `icm20948_init()`.
- [Core/Src/main.c](Core/Src/main.c) currently initializes it with `&hspi2`, `GPIOA`, and `GPIO_PIN_9`.
- The module still stores SPI/CS and scale/state values in globals, so it is configured for one active IMU context.
- Multiple physical IMUs are possible with shared or separate SPI resources, but require an instance/device-context refactor rather than repeated calls using module globals.

## Planned multi-IMU changes

- Replace module-global device configuration/state with a per-IMU context containing SPI handle, CS port/pin, scale factors, buffers/state, and configuration.
- Pass one separate device instance to initialization, read, and configuration operations.
- Serialize shared-bus SPI transactions and isolate read buffers.
- Keep AK09916 access instance-based because it is routed through the corresponding ICM-20948 I2C master.

## Collaborative constraints

- Explain the cause and possible solution one build error at a time.
- Make no code edits before asking for permission.
- Keep each proposed edit batch small, about four lines or fewer, and wait for permission before the next batch.
- Do not use broad rebuilds or destructive Git commands unless explicitly approved.
- For future work, prefer precise diffs and verify the smallest relevant build/test target.
