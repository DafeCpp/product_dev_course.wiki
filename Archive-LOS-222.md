# LOS-222 — Знаки каналов телеметрии несогласованы: yaw_rate_dps против yaw_deg, ось X акселерометра против направления движения

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-222/znaki-kanalov-telemetrii-nesoglasovany-yaw-rate-dps-protiv-yaw-deg-os).

## Сведения

- Статус: завершена
- Завершена: 2026-07-22
- Проект Linear: RC car
- Метки: Bug

## Описание

## Симптом

Обнаружено при валидации физ-модели (<issue id="72ab6c34-daf0-4253-830e-169a5cca47b6" href="https://linear.app/lostpointer/issue/LOS-32/fw-s26-validate-physics-model-against-real-ride-logs-rmse-fitting">LOS-32</issue>) на логах тест-запуска <issue id="f6689f02-7a68-426f-bb31-490a6f160776" href="https://linear.app/lostpointer/issue/LOS-213/testovyj-zapusk-mashinki">LOS-213</issue>: два канала телеметрии имеют знак, несогласованный с остальными каналами того же лога.

## Данные

1. `yaw_rate_dps` **инвертирован относительно** `yaw_deg`: corr(d yaw_deg/dt, yaw_rate_dps) = −0.94…−0.99 на всех 4 пригодных логах (forward_back, snake, right_round, left_round). Положительный steering (левый поворот, yaw_deg растёт) даёт отрицательный yaw_rate_dps.
2. **Ось X акселерометра (**`ax`**) смотрит назад по ходу движения**: corr(ax, dV/dt по speed_ms) = −0.89 на right_round; связь с pitch отсутствует (corr ~0.04), то есть это не проекция гравитации, а именно инверсия оси. Согласуется с отрицательным `vx` при положительном speed_ms в kids-логах (vx=−17.9 при speed=+17.9) — EKF интегрирует перевёрнутый ax, что также может подпитывать <issue id="329d141c-23bc-43f6-8731-88caac0d0f73" href="https://linear.app/lostpointer/issue/LOS-217/ekf-ocenka-skorosti-rashoditsya-do-nefizichnyh-znachenij-do-43-ms-bez">LOS-217</issue>.

## Последствия

* Любой потребитель телеметрии (портал, аналитика, SIL-валидация) должен знать про инверсии, иначе получает физически неверную интерпретацию.
* В `simlib/validation.py` (FW-S2.6) обе инверсии пока скомпенсированы в загрузчике логов с комментариями — после починки в прошивке эти компенсации нужно будет убрать.

## Что нужно

Привести знаковые конвенции всех каналов телеметрии к одной системе координат (предложение: правая тройка, x вперёд, левый поворот → yaw_rate > 0, согласованно с yaw_deg), проверить цепочку от драйвера IMU через body-transform до телеметрии. После фикса — убрать компенсации из `simlib/validation.py::load_drive_log`.

Источник: <issue id="72ab6c34-daf0-4253-830e-169a5cca47b6" href="https://linear.app/lostpointer/issue/LOS-32/fw-s26-validate-physics-model-against-real-ride-logs-rmse-fitting">LOS-32</issue> (валидация физ-модели), логи <issue id="f6689f02-7a68-426f-bb31-490a6f160776" href="https://linear.app/lostpointer/issue/LOS-213/testovyj-zapusk-mashinki">LOS-213</issue>.

## Связанные pull request и материалы

- [Fix IMU telemetry sign conventions (LOS-222)](https://github.com/DafeCpp/product_dev_course/pull/288)

## Связанные задачи / продолжение

- LOS-32 — FW-S2.6: Validate physics model against real ride logs (RMSE fitting, SimParams calibration)
- LOS-213 — Тестовый запуск машинки
- LOS-217 — EKF-оценка скорости расходится до нефизичных значений (до 43 м/с) без реального движения
- LOS-30 — FW-S2 [EPIC]: SIL simulation — firmware on physics model + validation on real rides
- LOS-221 — Yaw (ориентация) дрейфует в статике/при прямолинейном движении, gyro_z при этом ~0

