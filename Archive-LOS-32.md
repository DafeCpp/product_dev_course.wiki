# LOS-32 — FW-S2.6: Validate physics model against real ride logs (RMSE fitting, SimParams calibration)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-32/fw-s26-validate-physics-model-against-real-ride-logs-rmse-fitting).

## Сведения

- Статус: завершена
- Завершена: 2026-07-18
- Проект Linear: RC car
- Метки: Research

## Описание

## GitHub PR

[DafeCpp/product_dev_course#180](<https://github.com/DafeCpp/product_dev_course/pull/180>)

## Зачем

Closed-loop SIL (FW-S2.5) верен настолько, насколько физ-модель совпадает с реальным железом. Здесь — проверка и подгонка модели против реальных логов. Прошивка не нужна — чистый Python (scipy.optimize).

## Задачи

* Прогнать модель FW-S2.4 записанными командами (`rc_throttle/rc_steering` из `telemetry_log_*.csv`)
* Сравнить предсказанные `gyro_z`/`accel`/`yaw`/скорость с записанными — метрики RMSE/корреляция
* Подогнать `SimParams` через scipy.optimize / перебор
* Построить графики предсказание vs запись (matplotlib)
* Зафиксировать `SimParams` с единицами и провенансом

## Критерии приёмки

- [ ] Отчёт с метриками (RMSE/корреляция) по каналам на ≥2 логах
- [ ] Зафиксированные `SimParams` (с единицами/провенансом)
- [ ] Явный вывод: где модель применима, где — нет

**Зависит от:** FW-S2.4 (физ-модель — завершена)

**Файлы:** `firmware/sim/validation/`, `firmware/sim/reports/`

## Связанные pull request и материалы

- [feat(firmware): FW-S2.6 — валидация физ-модели на реальных логах (SIL Фаза 4)](https://github.com/DafeCpp/product_dev_course/pull/272)
- [feat(firmware): FW-S2.6 — валидация физ-модели на реальных логах (SIL Фаза 4)](https://github.com/DafeCpp/product_dev_course/pull/180)

## Связанные задачи / продолжение

- LOS-218 — slip_deg не считается в установившемся повороте, только в узком окне разгона ~0.3-0.5 м/с
- LOS-217 — EKF-оценка скорости расходится до нефизичных значений (до 43 м/с) без реального движения
- LOS-214 — Auto-test манёвры (start_test): машина не разгоняется, target_accel игнорируется
- LOS-216 — RC-приёмник иногда не регистрирует ввод (rc_throttle/rc_steering застревают на 0)
- LOS-215 — Kids Mode: throttle почти всегда обрезается независимо от силы нажатия газа
- LOS-213 — Тестовый запуск машинки
- LOS-33 — FW-S2.9: Vehicle profiles for physics model — named SimParams presets with JSON load/save
- LOS-224 — Подключить откалиброванные SimParams (fitted_params_2026_07_18) к closed-loop SIL и golden-фикстурам
- LOS-223 — Динамическая модель велосипеда в SIL: валидация Caf/Car на агрессивных манёврах
- LOS-222 — Знаки каналов телеметрии несогласованы: yaw_rate_dps против yaw_deg, ось X акселерометра против направления движения
- LOS-221 — Yaw (ориентация) дрейфует в статике/при прямолинейном движении, gyro_z при этом ~0

