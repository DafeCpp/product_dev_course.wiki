# LOS-13 — Firmware: Kids Mode Phase 4 — telemetry integration (anti_spin_active, kids_mode status)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-13/firmware-kids-mode-phase-4-telemetry-integration-anti-spin-active-kids).

## Сведения

- Статус: завершена
- Завершена: 2026-08-05
- Проект Linear: RC car
- Метки: Feature

## Описание

## Контекст

Kids Mode Phase 1 (MVP) реализован. Phase 4 — отображение статуса Kids Mode в телеметрии.

## Задачи

* Добавить `kids_mode_active` и `anti_spin_active` в `TelemetrySnapshot`
* Обновить `BuildTelemJson()` для включения полей Kids Mode
* Транслировать статус Kids Mode через WebSocket-телеметрию
* Добавить флаг `anti_spin_active` в телеметрический лог-кадр

**Источник:** `projects/rc_vehicle/docs/kids_mode_implementation_phase1.md` — Phase 4

## Связанные задачи

- Связаны: [LOS-286](Archive-LOS-286), [LOS-213](Archive-LOS-213)
