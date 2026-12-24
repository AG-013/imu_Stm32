# stm32_hal_icm20948

## Current

- STM32 HAL implementation for the ICM-20948 and AK09916.
- `icm20948_device_t` holds SPI/CS identity, scale factors, and an instance read buffer.
- ICM-20948 and AK09916 APIs/helpers are being converted to accept a device instance.
- Module-global SPI/CS/scale state and the static read buffer have been removed.
- Object initialization example: `icm20948_init(&imu1, &hspi2, GPIOA, GPIO_PIN_9);`
- Refactor build verification is pending final link validation.

## Upcoming: Multiple IMUs

- Finish call-site/build verification and add separate instances for additional IMUs.
- Serialize shared-bus SPI transactions and isolate their device state.
