# LOS-34 — Firmware: Unit test for CoM offset calculation (synthetic circular motion data)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-34/firmware-unit-test-for-com-offset-calculation-synthetic-circular).

## Сведения

- Статус: завершена
- Завершена: 2026-08-17
- Проект Linear: RC car
- Метки: Feature

## Описание

## Контекст

`ComOffsetCalibration` (круговая калибровка CW+CCW) реализована, но unit-тест расчёта смещения из синтетических данных отсутствует.

## Задача

Написать GTest: подать синтетические данные кругового движения (известное `(rx, ry)`), проверить что `ComOffsetCalibration` вычисляет смещение с допустимой погрешностью.

**Файл:** `projects/rc_vehicle/firmware/tests/`
**Связанные:** `common/com_offset_calibration.hpp`

**Источник:** `TESTING_TASKS.md` — Task 2, открытый пункт
