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

## Комментарии

**Иван Хохлов, 2026-07-18:** ## Готовые данные для первых 2 профилей (по итогам LOS-32)

LOS-32 (PR #272, замёржен) даёт ровно тот "подогнанный под конкретное шасси" профиль, который нужен по критерию приёмки "≥2-3 эталонных профиля":

- **`default`** — текущий дефолт `SimParams()` (прикидочные значения на глаз: max_accel=8.0, drag=0.8, servo=25°, τ=0.15с) — baseline "generic RC car" профиль.
- **`fitted_2026_07_18`** (или как назовём) — откалиброванный по 4 реальным заездам (joint-фит Nelder-Mead): max_accel=8.94 м/с², drag_coeff=1.128 1/с, servo_max_deg=20.4°, motor_tau=0.038с. Сейчас лежит как отдельная функция `simlib/sim_params.py::fitted_params_2026_07_18()`, не встроенная в реестр — при реализации `profiles.py` это первый кандидат на JSON-профиль (`firmware/sim/profiles/fitted_2026_07_18.json`), а `fitted_params_2026_07_18()` можно заменить на `load_profile(...)`.
- Провенанс и метрики (RMSE/corr) — в `sim/reports/validation-2026-07-18.md`.

Связано: LOS-224 (более узкая задача — явно решить, какой профиль по умолчанию использует closed-loop SIL и golden-фикстуры; естественно решается через `get_profile()` из этой задачи). LOS-223 (динамическая модель, Caf/Car) — когда будет подогнана, тоже ляжет сюда третьим/расширенным профилем.

## Связанные задачи

- Связаны: [LOS-223](Archive-LOS-223), [LOS-224](Archive-LOS-224), [LOS-32](Archive-LOS-32)
