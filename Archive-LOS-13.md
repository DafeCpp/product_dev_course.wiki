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

## Комментарии

**Иван Хохлов, 2026-08-04:** Из работы над LOS-286 (PR #320) — чтобы не потерялось. Заодно уточнение по текущему состоянию: первые три пункта чеклиста уже сделаны в коде, остался четвёртый плюс появились новые пробелы.

### Что уже реализовано

- `kids_mode_active` и `kids_anti_spin_active` есть в снапшоте — `common/control_components.hpp`, заполняются в `common/telemetry_builder.cpp:25-27`
- JSON-телеметрия отдаёт объект `kids_mode` с полями `active`, `anti_spin_active`, `throttle_limit` — `common/control_components.cpp:447-453`
- Через WebSocket идёт тот же JSON, отдельной работы не требует

### Что осталось и что добавилось

**1. Статусы лимитеров не выводятся никуда.** `KidsModeProcessor::IsAccelLimitActive()` и `IsSpeedLimitActive()` определены (`common/kids_mode_processor.hpp:98,106`), но не вызываются нигде, кроме тестов. Наружу торчит только `IsAntiSpinActive()`. При разборе заездов невозможно отличить, какой из трёх лимитеров срезал газ.

**2. Поле `active` стало неоднозначным.** В LOS-286 добавлен мастер-выключатель `kids_mode.limiters_enabled`: режим может быть Kids, а ограничители сняты. Сейчас `kids_mode_active = (drive_mode == DriveMode::Kids)`, то есть телеметрия скажет «active» при снятой защите. Нужен отдельный `limiters_enabled` в JSON (в снапшот конфига он уже попал — схема v2, `values[63]`).

**3. Лог-кадр — место есть.** Здесь я ранее ошибался и писал в PR, что свободных байт нет: в `TelemetryLogFrame` есть `uint8_t _pad[3]` (`common/telemetry_log.hpp:51`), то есть три байта доступны без роста кадра со 132 Б. Хватает на `anti_spin_active` из исходного чеклиста плюс ещё два флага; при желании все статусы лимитеров можно упаковать битами в один байт и оставить запас. Менять размер кадра не придётся — но `_pad` после этого кончится, следующее поле потребует роста.

### Ориентиры по коду

- снапшот и его заполнение: `common/telemetry_builder.cpp`, `common/control_components.{hpp,cpp}`
- лог-кадр: `common/telemetry_log.hpp` (есть `static_assert` на 132 Б)
- декодер CSV в вебе: `esp32_common/web/app.js`, `FIELD_OFFSETS`
- питоновский разбор логов: `tools/analyze_telemetry.py`

## Связанные задачи

- Связаны: [LOS-286](Archive-LOS-286), [LOS-213](Archive-LOS-213)
