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
- [Core/Src/imu_bringup.c](Core/Src/imu_bringup.c) is in progress converting ICM-20948 and AK09916 APIs/helpers to pass `icm20948_device_t *`.
- The device context holds SPI/CS identity, scale factors, and an instance read buffer.
- [Core/Src/main.c](Core/Src/main.c) declares `imu1` and initializes it from `main.c` with `&hspi2`, `GPIOA`, and `GPIO_PIN_9`.
- Module-global SPI/CS/scale state and the static read buffer have been removed.
- Object/refactor linking is pending re-verification after the linker-script path update.

## Planned multi-IMU changes

- Finish call-site/build verification and add separate device instances for additional IMUs.
- Serialize shared-bus SPI transactions and isolate each device’s state/buffers.
- Keep AK09916 access tied to its corresponding ICM-20948 device context.

## Collaborative constraints

- Explain the cause and possible solution one build error at a time.
- Make no code edits before asking for permission.
- Keep each proposed edit batch small, about four lines or fewer, and wait for permission before the next batch.
- Do not use broad rebuilds or destructive Git commands unless explicitly approved.
- For future work, prefer precise diffs and verify the smallest relevant build/test target.
