# stm32_hal_icm20948

## Current

- STM32 HAL implementation for the ICM-20948 and AK09916.
- `imu_bringup.h` includes HAL declarations and uses an include guard.
- `icm20948_init()` receives the SPI handle and chip-select GPIO port/pin from `main.c`.
- SPI and chip-select operations use the configuration passed by the caller.
- Current call example: `icm20948_init(&hspi2, GPIOA, GPIO_PIN_9);`

## Upcoming: Multiple IMUs

- Replace module-global SPI, chip-select, scale, and state variables with a per-IMU device context.
- Pass a separate device instance to initialization and read/configuration functions for each physical IMU.
- Store independent SPI/CS settings and sensor configuration for each IMU.
- Serialize shared-bus SPI transactions and provide separate read buffers.
