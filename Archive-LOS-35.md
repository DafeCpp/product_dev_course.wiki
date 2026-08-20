# LOS-35 — Firmware: Testing Web UI page — test mode buttons, live charts, log download

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-35/firmware-testing-web-ui-page-test-mode-buttons-live-charts-log).

## Сведения

- Статус: завершена
- Завершена: 2026-08-17
- Проект Linear: RC car
- Метки: Feature

## Описание

## Контекст

WS-команды `start_test`, `calibrate_trim`, `start_com_calib` зарегистрированы, streaming телеметрии работает. Нужна отдельная страница в embedded Web UI (ESP32) для удобной работы на испытаниях.

## Открытые пункты

- [ ] Отдельная страница/вкладка "Testing" в Web UI
- [ ] Кнопки запуска тестовых режимов (straight, circle, step) с параметрами
- [ ] Live-графики: `yaw_rate`, `speed`, `accel`, `slip_angle` во время теста
- [ ] Скачивание лога (бинарный `/api/log.bin` — уже реализован)
- [ ] Отображение текущих trim-значений и CoM offset

**Файлы:** `esp32_s3/main/` (embedded web UI JS/HTML)

**Источник:** `TESTING_TASKS.md` — Task 7
