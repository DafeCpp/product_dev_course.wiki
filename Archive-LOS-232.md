# LOS-232 — EKF: продольная скорость разгоняется до 90 м/с на неровной дороге (нет компенсации гравитации в Predict)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-232/ekf-prodolnaya-skorost-razgonyaetsya-do-90-ms-na-nerovnoj-doroge-net).

## Сведения

- Статус: завершена
- Завершена: 2026-07-23
- Проект Linear: RC car

## Описание

## Симптом

В заезде по неровной дороге `test_runs/telemetry_log_long_day_19_26.csv` (9.7 мин, 91 Гц) оценка скорости EKF доходит до **90.7 м/с**, при том что RC-машинка физически не едет быстрее ~10 м/с. **21% семплов** заезда показывают `speed > 10 м/с`. Характерная «пила»: скорость интегрируется с фантомным ускорением **\~4.5 м/с²** (1.4 → 46 м/с за 1 секунду), затем изредка срывается назад к ~1.4 м/с при редком срабатывании ZUPT.

`ekf_vx_var` при этом упирается в потолок **1000** — фильтр «знает», что оценка недостоверна, но исправить её нечем.

## Корневая причина (подтверждена в коде)

`projects/rc_vehicle/firmware/common/vehicle_ekf.cpp:221` — `Predict()` интегрирует **сырой** акселерометр по оси X кузова без компенсации гравитации и без разворота по тангажу/крену:

```cpp
// UpdateFromImu -> Predict(ax_g * kG, ...)
x_[0] = vx + dt * (ax + r * vy);   // ax = raw ax_g*g, БЕЗ вычитания g·sin(pitch)
```

На неровной дороге тангаж «гуляет» на ±30…80° (в логе pitch ∈ [-80°, +40°], roll ±180°). Проекция гравитации на ось X кузова `g·sin(30°) ≈ 4.9 м/с²` целиком уходит в скорость — ровно тот фантомный разгон, что виден в логе.

Единственный якорь скорости без энкодера — **ZUPT** (`vehicle_ekf.cpp:227`), но он загейчен тремя условиями одновременно: `throttle ≤ 2%` **И** `|a| ≈ 1g ±0.05` **И** `|gz| < 3 дпс`. На непрерывном движении по ухабам эти условия почти никогда не совпадают (`zupt_status` залипает на 2 во время всего разгона) → vx уходит в разнос. На ровной дороге с частыми остановками фильтр самокорректировался, поэтому баг раньше не всплывал.

## Последствия

* `speed_ms` непригодна для любой логики, зависящей от скорости (drive modes, Kids Mode по скорости, детекция заноса).
* `slip_deg = atan2(vy, vx)` тоже мусор (в логе до 170°) → **анализ заносов по этому заезду невозможен**.

## Предлагаемое решение

Компенсировать гравитацию в `Predict`: развернуть вектор ускорения в горизонт по pitch/roll из Madgwick и вычесть g перед интегрированием (либо вычитать `g·sin(pitch)` / `g·sin(roll)·cos(pitch)` из соответствующих осей кузова). Добавить GTest на прогон с ненулевым тангажом (скорость не должна расти при неподвижном стенде под наклоном).

## Данные

Диагностические графики приложены (07_ekf_divergence — пила скорости и насыщение дисперсии; 08_rough_road — экскурсии тангажа как источник утечки g).

## Связанные pull request и материалы

- [fix(rc-vehicle): grav-comp EKF на независимом от акселерометра тангаже (LOS-232, LOS-240)](https://github.com/DafeCpp/product_dev_course/pull/290)
- [fix(rc-vehicle): компенсация гравитации в EKF на неровной дороге (LOS-232)](https://github.com/DafeCpp/product_dev_course/pull/287)
- [10 — EKF speed before/after gravity compensation (real-log replay)](https://uploads.linear.app/11da1653-60cf-4a2c-9b9d-7abe7b10ccdb/09b72337-3fc4-474b-9007-e693b668fd1f/de9eb637-28ea-44e3-9765-1d4cb9838c64)
- [fix(rc-vehicle): компенсация гравитации в EKF на неровной дороге (LOS-232)](https://github.com/DafeCpp/product_dev_course/pull/284)
- [09 — Heading &amp; magnetometer divergence (see LOS-234)](https://uploads.linear.app/11da1653-60cf-4a2c-9b9d-7abe7b10ccdb/da60fa92-c7ce-44e4-a685-f1b4bc55d2b3/a866de9e-e74c-48ed-a152-1ead2eed21ec)
- [08 — Rough-road signature (4g shocks, gyro ±290 dps, pitch/roll excursions)](https://uploads.linear.app/11da1653-60cf-4a2c-9b9d-7abe7b10ccdb/012df522-3bdf-4861-a470-475606c217c8/37a88989-981f-4b27-943f-65a780d29ead)
- [07 — EKF velocity divergence (speed→90 m/s, vx_var saturation, ZUPT gated)](https://uploads.linear.app/11da1653-60cf-4a2c-9b9d-7abe7b10ccdb/9f64543c-b9b0-4488-9ec9-ab57d5b301e4/6a892c71-4f26-4d99-bcb6-71b3de6cc0e8)

## Связанные задачи / продолжение

- LOS-218 — slip_deg не считается в установившемся повороте, только в узком окне разгона ~0.3-0.5 м/с
- LOS-30 — FW-S2 [EPIC]: SIL simulation — firmware on physics model + validation on real rides
- LOS-166 — [EPIC] Firmware core: упростить архитектуру ядра и стабилизации без изменения поведения
- LOS-241 — Повернуть filtered_gz (yaw rate) в СК машины для всех потребителей
- LOS-234 — Курс: yaw(Madgwick) и ekf_yaw расходятся до 180° при магнитных помехах

