# LOS-256 — EKF-обновления (~875-880 мкс) — крупнейшая необъяснённая алгоритмическая стоимость

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-256/ekf-obnovleniya-875-880-mks-krupnejshaya-neobuyasnyonnaya).

## Сведения

- Статус: завершена
- Завершена: 2026-08-17
- Проект Linear: RC car

## Описание

## Контекст

Прогон `RC_PROFILE_LOOP` (LOS-219/250, PR #297) разбил стадию `sens` (~965-970 мкс) на `snapshot` (BuildSensorSnapshot+ComOffset, ~58 мкс — копеечно) и `ekf` (ротация/TiltEstimator/EKF-обновления, ~875-880 мкс, до 1014-1021 мкс max).

После того как SPI/mag/snapshot оказались объяснены и/или дешевле ожидаемого, EKF-блок — теперь крупнейшая **необъяснённая** алгоритмическая стоимость во всей системе (больше, чем IMU SPI-чтение).

## Что сделать

1. Разбить дальше: `RotateToVehicleFrame`, `TiltEstimator::Update()`, `ctx_.ekf.UpdateFromImu()`, `ctx_.ekf.UpdateSpeed()`, `ctx_.ekf.UpdateNonHolonomic()`, `ctx_.ekf.UpdateHeading()` — раздельные тайминги по той же схеме, что уже применена для sens/comp (см. `control_loop_processor.cpp` `UpdateSensorsAndEkf()`).
2. Посмотреть на саму реализацию `VehicleEkf` (`common/vehicle_ekf.cpp/hpp`) — размер state-вектора/матриц, есть ли инверсия матрицы на каждый тик, float vs double, использование `std::` контейнеров/аллокаций в горячем пути.

## Не блокирует остальное

Независимо от LOS-249/252/253/254/255 — эффект комбинируется, но требует отдельного анализа алгоритма, а не только измерений.

## Связано

LOS-219 / LOS-250.

## Связанные задачи

- Связаны: [LOS-219](Archive-LOS-219), [LOS-250](Archive-LOS-250)
