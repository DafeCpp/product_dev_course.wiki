# LOS-285 — Kids Mode: speed limiter постоянно висит на потолке −50% и делает кривую газа немонотонной — «плохо едет вперёд»

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-285/kids-mode-speed-limiter-postoyanno-visit-na-potolke-50percent-i-delaet).

## Сведения

- Статус: завершена
- Завершена: 2026-08-15
- Проект Linear: RC car
- Метки: Bug

## Описание

## Симптом

Жалоба водителя после дневного заезда 02.08.26: **в детском режиме плохое движение вперёд** — машина вяло разгоняется, и «сильнее нажать» не помогает.

## Данные

`test_runs/telemetry_log_day_02_08_26.csv`, Kids-сегмент ts 37962–123585 (85.6 с). Впервые доступен снапшот конфига (<issue id="22488058-6ca3-4aef-9cfc-cf37dcd990c0" href="https://linear.app/lostpointer/issue/LOS-40/fw-r19-config-snapshot-as-event-in-telemetry-stab-params-at-run">LOS-40</issue>) — и он показывает, что на устройстве `kids_mode.speed_limit_enabled = **true**` (в коде дефолт `false`), `max_speed_ms = 1.5`, `speed_limit_gain = 1.5`, `throttle_limit = 0.5`, `filter.motor_speed_gain = 8.0`.

Отношение `cmd_throttle / rc_throttle` в кадрах с газом вперёд:

| Условие | медиана cmd/rc |
| -- | -- |
| `speed_ms ≤ 1.4` | **1.000** |
| `speed_ms > 1.4` | **0.500** |

То есть лимитер либо не трогает газ вовсе, либо режет ровно вдвое — он всё время упёрт в свой потолок `kSpeedReductionMax = 0.5`. Доля кадров в зоне срезания росла по ходу заезда: 73% → 86% → 97%.

## Кривая газа немонотонна

Эмпирическая передаточная характеристика по логу (медианы по корзинам стика):

| стик | 0.15–0.20 | 0.20–0.25 | 0.25–0.30 | 0.30–0.35 | 0.35–0.40 | 0.40–0.45 |
| -- | -- | -- | -- | -- | -- | -- |
| `cmd_throttle` | 0.177 | **0.206** | 0.182 | **0.172** | 0.188 | 0.208 |

Это ровно то, что даёт модель из конфига: до стика ≈0.22 лимитер спит, после — включается и режет. **Нажатие сильнее с 0.22 до 0.32 уменьшает газ с 0.206 до 0.172**, и вернуться к прежней тяге удаётся только к стику ~0.45. На руле это ощущается как «машина не едет и не реагирует на газ» — и объясняет, почему добавить газу не помогает.

Потолок тоже съеден: при стике в упор (0.5) `cmd_throttle = 0.25` вместо `throttle_limit = 0.5`.

## Корень

`common/kids_mode_processor.cpp::ApplySpeedLimit`:

```cpp
const float excess = std::max(speed - release_speed, 0.0f);
const float reduction = std::min(excess * km.speed_limit_gain, kSpeedReductionMax); // 0.5
throttle *= (1.0f - reduction);
```

Две отдельные проблемы складываются:

1. **Скорость в лимитер приходит не измеренная, а смоделированная от стика.** `motor_model_enabled = true`, и `VehicleStateEstimator` каждый тик кормит EKF якорем `expected_speed = motor_speed_gain · (|thr| − deadzone)/(1 − deadzone)` = `8.0 · (thr − 0.05)/0.95`. При стике 0.37 это 2.7 м/с — и наблюдаемая `speed_ms` в логе как раз 2.4–2.6 при `ekf_vx_var = 0.58` (то есть лимитер ей доверяет, гейты из <issue id="5b354c41-f061-4846-8aa9-928c8e0bfab1" href="https://linear.app/lostpointer/issue/LOS-215/kids-mode-throttle-pochti-vsegda-obrezaetsya-nezavisimo-ot-sily">LOS-215</issue>/PR #292 не срабатывают: EKF формально не разошёлся). Фактически лимитер реагирует на положение стика, а не на скорость, и `max_speed_ms = 1.5` при `motor_speed_gain = 8` превышается уже на стике 0.23.
2. **Жёсткий потолок 0.5 не даёт лимитеру сойтись.** Если 50% газа всё ещё дают больше `max_speed_ms`, ограничение перестаёт быть ограничением скорости и вырождается в постоянный «налог» −50%. Машина всё равно едет ~3 м/с (по модели), просто вяло — худший из обоих миров.

## Что нужно

* Решить, чем лимитер меряет скорость. Пока `motor_speed_gain` не откалиброван по реальной скорости, гейтить лимитер на наличие независимого измерения (или считать `motor_speed_gain` источником, непригодным для лимитера) — иначе это обратная связь стик → «скорость» → срезание стика.
* Убрать немонотонность: коррекция должна быть непрерывной по стику (например, ограничивать *целевую* скорость/газ, а не умножать на скачкообразный коэффициент), чтобы «нажал сильнее» никогда не означало «поехал медленнее».
* Пересмотреть `kSpeedReductionMax = 0.5` вместе с `max_speed_ms`: либо лимитер способен удержать заданную скорость, либо порог должен быть достижим в пределах разрешённого срезания.
* Проверить дефолты на устройстве: в NVS `speed_limit_enabled = true`, хотя в коде дефолт `false` — стоит понять, откуда так, и синхронизировать.

Связано: <issue id="5b354c41-f061-4846-8aa9-928c8e0bfab1" href="https://linear.app/lostpointer/issue/LOS-215/kids-mode-throttle-pochti-vsegda-obrezaetsya-nezavisimo-ot-sily">LOS-215</issue> (тот же лимитер, но там причиной была разошедшаяся EKF; здесь EKF «здорова», проблема в параметрах и форме кривой), <issue id="3eba1dd3-3d5d-4faf-b611-36edf0da31c1" href="https://linear.app/lostpointer/issue/LOS-230/kids-mode-svoj-slew-rate-ignoriruet-nastrojku-otzyvchivosti-i">LOS-230</issue> (slew в Kids, вторая половина жалобы «медленно едет»).

Источник: <issue id="f6689f02-7a68-426f-bb31-490a6f160776" href="https://linear.app/lostpointer/issue/LOS-213/testovyj-zapusk-mashinki">LOS-213</issue> (дневной заезд 02.08.26).

## Связанные pull request и материалы

- [fix(rc-vehicle): детерминированный потолок мотор-модели вместо множительного speed limiter Kids (LOS-285)](https://github.com/DafeCpp/product_dev_course/pull/323)

## Связанные задачи / продолжение

- LOS-40 — FW-R19: Config snapshot as event in telemetry (stab params at run start/change)
- LOS-230 — Kids Mode: свой slew rate игнорирует настройку отзывчивости и блокирует торможение
- LOS-213 — Тестовый запуск машинки
- LOS-215 — Kids Mode: throttle почти всегда обрезается независимо от силы нажатия газа
- LOS-30 — FW-S2 [EPIC]: SIL simulation — firmware on physics model + validation on real rides
- LOS-287 — SIL: модель шума/тряски дороги в sensors.py, откалиброванная по логам заездов
- LOS-286 — Kids Mode: выключение стабилизации (enabled=false) не отключает лимитеры Kids — газ по-прежнему режется вдвое

