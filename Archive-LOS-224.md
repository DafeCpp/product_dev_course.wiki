# LOS-224 — Подключить откалиброванные SimParams (fitted_params_2026_07_18) к closed-loop SIL и golden-фикстурам

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-224/podklyuchit-otkalibrovannye-simparams-fitted-params-2026-07-18-k).

## Сведения

- Статус: завершена
- Завершена: 2026-08-17
- Проект Linear: RC car
- Метки: Improvement

## Описание

## Контекст

[LOS-32](Archive-LOS-32) (FW-S2.6, PR #272, замёржен) подогнал `SimParams` под реальные заезды и зафиксировал их в `simlib/sim_params.py::fitted_params_2026_07_18()` (max_accel=8.94, drag=1.128, servo_max_deg=20.4, motor_tau=0.038). Но эта функция — отдельная, ничем не вызывается.

**Дефолт** `SimParams()` **(mass=3.0, max_accel=8.0, drag=0.8, servo=25°, τ=0.15с) не менялся.** `VehicleModel()`/`ClosedLoopSim()` без явных params продолжают использовать старые прикидочные значения. То есть:

* closed-loop SIL (FW-S2.5) — работает на неоткалиброванной модели.
* golden-фикстуры (FW-S2.2, `gen_golden.py`) — сгенерированы на неоткалиброванных значениях.
* `test_vehicle_model.py`, `test_sensors.py` — используют `SimParams()` дефолт, могут неявно закладываться на конкретные числа.

Валидация по факту осталась "на бумаге" в отчёте `sim/reports/validation-2026-07-18.md`, не влияя на реальное поведение симулятора.

## Что нужно

* Решить: заменить дефолт `SimParams()` целиком на откалиброванные значения, либо явно передавать `fitted_params_2026_07_18()` в `ClosedLoopSim`/plausibility-тесты, оставив дефолт как "generic RC car" baseline.
* Если меняются дефолты — перегенерировать golden-фикстуры (`gen_golden.py`) и обновить/проверить `test_vehicle_model.py`, `test_sensors.py`, plausibility/kids-mode тесты на предмет неявных зависимостей от старых чисел.
* Прогнать полный SIL suite (`pytest` + `sim_host` GTest) после переключения, чтобы убедиться, что stabilization/oversteer-логика не флакает на новых параметрах (было прецедентное решение по флаку от CPU/оптимизации — SIL-тест R22, #187, посмотреть на аналогичный риск).

## Критерии приёмки

- [ ] Осознанное решение зафиксировано (дефолт заменён ИЛИ явная передача в конкретных местах) с обоснованием в PR
- [ ] Golden-фикстуры и все SIL/plausibility тесты проходят на актуальных параметрах
- [ ] Понятно из кода/документации, какие параметры сейчас реально используются closed-loop SIL

Источник: [LOS-32](Archive-LOS-32).

## Связанные задачи

- Связаны: [LOS-32](Archive-LOS-32), [LOS-33](Archive-LOS-33)
