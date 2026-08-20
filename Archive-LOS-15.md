# LOS-15 — Firmware: Auto-calibration via manual throttle (operator drives, firmware collects IMU data)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-15/firmware-auto-calibration-via-manual-throttle-operator-drives-firmware).

## Сведения

- Статус: завершена
- Завершена: 2026-08-17
- Проект Linear: RC car
- Метки: Feature

## Описание

## Проблема

Авто-калибровка с фиксированным `throttle` ненадёжна: при разном заряде батареи одно и то же PWM даёт разную скорость.

## Решение (Phase 1 — рекомендуется)

Оператор газует сам, прошивка только собирает данные IMU. Нет зависимости от точности EKF и заряда батареи.

## Реализация

* Режим `auto_calibration` в котором прошивка пишет IMU-данные в лог, но не управляет throttle самостоятельно
* Запуск через WebSocket-команду, остановка по таймеру или команде
* Данные телеметрии сохраняются в ring buffer для последующей обработки

**Зависимости:** нет.

**Источник:** `projects/rc_vehicle/docs/improvement_ideas.md` — идея №1

## Связанные задачи

- Связаны: [LOS-161](Archive-LOS-161)
