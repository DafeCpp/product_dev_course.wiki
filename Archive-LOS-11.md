# LOS-11 — Firmware: Kids Mode Phase 2 — WebSocket API for kids_mode config

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-11/firmware-kids-mode-phase-2-websocket-api-for-kids-mode-config).

## Сведения

- Статус: завершена
- Завершена: 2026-07-26
- Проект Linear: RC car
- Метки: Feature

## Описание

## Контекст

Kids Mode Phase 1 (MVP) реализован: `KidsModeConfig`, `KidsModeProcessor`, интеграция в `VehicleControlUnified`. Следующий шаг — управление через WebSocket API.

## Задачи

* JSON сериализация/десериализация `kids_mode` в `stabilization_config_json.cpp`
* Обработчик `set_kids_preset` в `ws_command_handlers.cpp`
* Обработчик `get_kids_presets` в `ws_command_handlers.cpp`
* Обновить `set_stab_config` для поддержки `kids_mode`

## Пресеты

* `Custom` — пользовательские настройки
* `Toddler` (3–5 лет)
* `Child` (6–9 лет)
* `Preteen` (10–12 лет)

**Источник:** `projects/rc_vehicle/docs/kids_mode_implementation_phase1.md` — Phase 2

## Комментарии

**Иван Хохлов, 2026-07-26:** Закрыто после аудита: WebSocket-команды `set_kids_preset` и `get_kids_presets`, а также сериализация `kids_mode` уже реализованы в прошивке.

## Связанные задачи

- Связаны: [LOS-161](Archive-LOS-161)
