# LOS-221 — Yaw (ориентация) дрейфует в статике/при прямолинейном движении, gyro_z при этом ~0

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-221/yaw-orientaciya-drejfuet-v-statikepri-pryamolinejnom-dvizhenii-gyro-z).

## Сведения

- Статус: завершена
- Завершена: 2026-07-27
- Проект Linear: RC car
- Метки: Bug

## Описание

## Симптом

`yaw_deg` (фьюженная ориентация, вероятно Madgwick + магнитометр) заметно дрейфует со временем даже когда `gz` (сырой гироскоп по Z) остаётся близким к нулю — то есть машина не вращается, а yaw "уезжает".

## Данные телеметрии

* **Boot-лог первого запуска** (см. <issue id="f6689f02-7a68-426f-bb31-490a6f160776" href="https://linear.app/lostpointer/issue/LOS-213/testovyj-zapusk-mashinki">LOS-213</issue>): сразу после калибровки, машина неподвижна, `gz` держится ~0.0-0.1 dps, а `yaw_deg` в DIAG-выводе растёт 23.7° → 75.6° → 122.5°…122.8° за ~110 сек.
* `test_runs/telemetry_log_forward_back.csv` (26.1с, движение вперёд/назад по прямой): `yaw_deg` дрейфует 114.08° → 132.30° (~18° за 26 сек) во время прямолинейного движения, где реального изменения курса быть не должно.

## Гипотеза

Баг в фильтре ориентации (Madgwick) или в калибровке/коррекции по магнитометру — интегратор курса не стабилизируется относительно магнитного поля, либо коррекция от акселерометра/магнитометра недостаточна и yaw дрейфует на одном лишь смещении гироскопа.

## Почему это важно сейчас

Блокирует/искажает <issue id="72ab6c34-daf0-4253-830e-169a5cca47b6" href="https://linear.app/lostpointer/issue/LOS-32/fw-s26-validate-physics-model-against-real-ride-logs-rmse-fitting">LOS-32</issue> (валидация физ-модели на реальных логах, RMSE по gyro_z/accel/yaw/speed): yaw_deg как "ground truth" для сравнения с предсказанием модели ненадёжен на длинных прогонах — RMSE по yaw-каналу будет включать этот дрейф, а не только ошибку физ-модели. Для <issue id="72ab6c34-daf0-4253-830e-169a5cca47b6" href="https://linear.app/lostpointer/issue/LOS-32/fw-s26-validate-physics-model-against-real-ride-logs-rmse-fitting">LOS-32</issue> стоит либо использовать gyro_z напрямую (сырую угловую скорость) вместо интегрированного yaw_deg, либо ограничиться короткими окнами, либо явно задокументировать эту ошибку ground truth в отчёте (см. критерий приёмки <issue id="72ab6c34-daf0-4253-830e-169a5cca47b6" href="https://linear.app/lostpointer/issue/LOS-32/fw-s26-validate-physics-model-against-real-ride-logs-rmse-fitting">LOS-32</issue> "где модель применима, где нет").

## Что нужно

* Найти код фьюжна ориентации и разобраться, почему дрейф не гасится коррекцией от магнитометра/акселерометра.
* Проверить, не связано ли с недавней калибровкой магнитометра (см. `mag_nvs: Loaded v2 mag calib` в boot-логе).

Источник: <issue id="f6689f02-7a68-426f-bb31-490a6f160776" href="https://linear.app/lostpointer/issue/LOS-213/testovyj-zapusk-mashinki">LOS-213</issue> (результаты тестового запуска).

## Связанные pull request и материалы

- [fix(firmware): засевать курс из магнитометра при калибровке (LOS-221)](https://github.com/DafeCpp/product_dev_course/pull/308)

## Связанные задачи / продолжение

- LOS-222 — Знаки каналов телеметрии несогласованы: yaw_rate_dps против yaw_deg, ось X акселерометра против направления движения
- LOS-229 — Фильтр ориентации выдаёт фантомный поворот на 90° в полном покое
- LOS-213 — Тестовый запуск машинки
- LOS-32 — FW-S2.6: Validate physics model against real ride logs (RMSE fitting, SimParams calibration)
- LOS-26 — FW-R14: Madgwick fused yaw drifts at static tilt (7–8°/s with gz≈0)
- LOS-166 — [EPIC] Firmware core: упростить архитектуру ядра и стабилизации без изменения поведения

