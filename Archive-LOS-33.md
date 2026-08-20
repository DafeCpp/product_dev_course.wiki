# LOS-33 — FW-S2.9: Vehicle profiles for physics model — named SimParams presets with JSON load/save

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-33/fw-s29-vehicle-profiles-for-physics-model-named-simparams-presets-with).

## Сведения

- Статус: завершена
- Завершена: 2026-07-18
- Проект Linear: RC car
- Метки: Research

## Описание

## Зачем

Физ-модель (FW-S2.4) параметризована через `SimParams`, но параметры заданы дефолтами в коде. Нужно быстро переключаться между конфигурациями машины (масса, база, мотор, серво, шины) и хранить подогнанные под конкретное шасси параметры (результат FW-S2.6).

## Задачи

* `simlib/profiles.py` — реестр именованных профилей: `get_profile(name)`, `list_profiles()`
* **Файловый формат JSON**: `load_profile(path) -> SimParams`, `save_profile(params, path)`; каталог `firmware/sim/profiles/` с эталонными json
* **Интеграция:** `validate_logs.py --profile <name|path>`, `ClosedLoopSim(params=get_profile(...))`, replay/сценарии параметризуются профилем
* **Тесты:** round-trip JSON; модель ведёт себя различно с разными профилями; неизвестный профиль → понятная ошибка

## Критерии приёмки

- [ ] ≥2–3 эталонных именованных профиля + загрузка/сохранение JSON
- [ ] CLI и гарнесс умеют выбирать профиль
- [ ] pytest: round-trip, различие поведения между профилями

**Зависит от:** FW-S2.4 (физ-модель), FW-S2.5, FW-S2.6

**Файлы:** `firmware/sim/simlib/profiles.py`, `firmware/sim/profiles/*.json`

## Связанные задачи

- Связаны: [LOS-223](Archive-LOS-223), [LOS-224](Archive-LOS-224), [LOS-32](Archive-LOS-32)
