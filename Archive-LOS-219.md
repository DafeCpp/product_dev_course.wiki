# LOS-219 — Control loop работает на ~365-395 Hz вместо целевых 500 Hz

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-219/control-loop-rabotaet-na-365-395-hz-vmesto-celevyh-500-hz).

## Сведения

- Статус: завершена
- Завершена: 2026-07-25
- Проект Linear: RC car
- Метки: Bug

## Описание

## Симптом

Диагностический вывод прошивки (`DIAG: loop=... Hz`) стабильно показывает ~365-395 Hz вместо заявленных 500 Hz (2мс период, `ControlLoopConfig::kPeriodMs=2` в `common/config.hpp:12`).

## Уже известно из кода (см. диагностику в <issue id="f6689f02-7a68-426f-bb31-490a6f160776" href="https://linear.app/lostpointer/issue/LOS-213/testovyj-zapusk-mashinki">LOS-213</issue>)

1. **Встроенный профайлер по стадиям уже есть, но выключен.** В `control_loop_processor.cpp` есть `PROF_START()/PROF_LAP()` по стадиям (`comp/sens/ctrl/stab/pwm/telem`), собран под флагом `RC_PROFILE_LOOP`, который нигде не определён в CMakeLists/sdkconfig. Нужно включить (по аналогии с `RC_TELEM_SEND_INTERVAL_MS` в `esp32_s3/CMakeLists.txt`).
2. **Сильная гипотеза:** `nvs_commit` **при изменении stab-config через WebSocket.** `ws_command_handlers.cpp` вызывает `SetConfig(..., save_to_nvs=true)` без debounce на каждое изменение → синхронный flash write гасит кэш на обоих ядрах ESP32-S3, включая control-таск (max priority, core 1, `vehicle_control_platform_esp32.cpp:29,305`). Проверка: сравнить Hz в простое UI vs при активном перетаскивании слайдера тюнинга.
3. IMU SPI зафиксирован на 500 kHz как workaround под "нестабильность на длинных проводах" (`esp32_s3/main/config.hpp:43`) — проверить на коротких/качественных проводах.
4. CPU работает на 160 MHz вместо максимальных 240 MHz (`sdkconfig: CONFIG_ESP_DEFAULT_CPU_FREQ_MHZ_160=y`).
5. I2C-магнитометр читается каждую 5-ю итерацию с таймаутом 50мс (`mmc5983_i2c.cpp`) — при глюке шины может подвесить control-таск на 50мс.

## Что нужно

Пройти диагностическую последовательность выше по порядку (профайлер → NVS-гипотеза → SPI/CPU freq → I2C) и определить основной источник потерь.

Источник: <issue id="f6689f02-7a68-426f-bb31-490a6f160776" href="https://linear.app/lostpointer/issue/LOS-213/testovyj-zapusk-mashinki">LOS-213</issue> (результаты тестового запуска, первый boot-лог).

## Связанные pull request и материалы

- [fix(rc-vehicle): расширить профайлер control loop max/outlier-трекингом (LOS-219)](https://github.com/DafeCpp/product_dev_course/pull/297)

## Связанные задачи / продолжение

- LOS-213 — Тестовый запуск машинки
- LOS-220 — run_self_test завершается FAIL (10 checks), нет детализации какие именно

