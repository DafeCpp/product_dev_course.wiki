# LOS-283 — Стабилизация интегрирует собственный выход при потере RC/WiFi — cmd_throttle уходит в ±1.0 за ~40 мс (stale persistent_.command)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-283/stabilizaciya-integriruet-sobstvennyj-vyhod-pri-potere-rcwifi-cmd).

## Сведения

- Статус: завершена
- Завершена: 2026-08-15
- Проект Linear: RC car
- Метки: Bug

## Описание

## Симптом

`cmd_throttle` уходит в **±1.0** при `rc_throttle = 0`, в окне между пропаданием RC и срабатыванием failsafe. Воспроизводится в обоих заездах 02.08.26:

**Дневной** (`test_runs/telemetry_log_day_02_08_26.csv`, Normal mode):

* ts 630→694 (~64 мс): `cmd_throttle` 0.18 → 0.27 → 0.41 → 0.56 → 0.75 → 0.96 → **1.00**, при `rc_throttle = 0`, `pitch_deg` растёт 9.6° → 18.3°.
* ts 8236→8256 (~20 мс): `cmd_throttle` −0.28 → **−1.00**, `pitch_deg ≈ −31°`. **Applied throttle успел дойти до −0.41** (реальный PWM на моторе), потому что slew rate в тот момент был 10/с.

**Ночной** (`telemetry_log_night_02_08_26.csv`, Normal mode): ts 297469 и 360705 — тот же паттерн, до +0.87/+0.85, applied 0.16.

Знак `cmd_throttle` **всегда совпадает со знаком** `pitch_deg`: +18° → +1.0, −31° → −1.0. Оба эпизода заканчиваются обнулением всех каналов — это failsafe.

## Корень (исправлено — предыдущая версия задачи указывала не туда)

~~SlipAngleController без low-speed гейта~~ — **неверно**: все эпизоды в Normal mode, где `slip_angle_active = false` (`drive_modes.hpp`), то есть `SlipAngleController::Process` вообще не вызывается. Гейт там добавить всё равно стоит, но к этому багу он отношения не имеет.

Настоящая причина — в `common/control_loop_processor.cpp`:

```cpp
ControlTickState state{.command = persistent_.command};   // ← выход ПРОШЛОГО тика
...
SelectControlSource(input.sensors, state.command.throttle, state.command.steering);
```

`SelectControlSource()` (`control_loop_helpers.hpp:25`) при отсутствии и RC, и Wi-Fi **возвращает false, не трогая аргументы**. А `persistent_.command` (строка 120) хранит команду **после** стабилизации. При этом стадии пайплайна не идемпотентны — они прибавляют коррекцию к тому, что получили:

```cpp
// PitchCompensator::Process, stabilization_pipeline.cpp:126-131
const float correction = clamp(cfg.pitch_comp.gain * input.pitch_deg, ±max_correction);
throttle = clamp(throttle + correction * input.stabilization_weight, -1.0f, 1.0f);
```

Пока источник управления жив, стик каждый тик перезаписывает `throttle` — накопления нет. Как только источник пропал, вход стадии = её же выход прошлого тика → чистый интегратор: `throttle += gain·pitch` каждые 2 мс, до упора в ±1.0.

Численно сходится: `gain = 0.01`, `pitch ≈ 18°` → +0.18 за тик при 500 Гц; наблюдаемый разгон 0.18 → 1.0 занял ~64 мс. Во втором эпизоде `pitch ≈ −31°` даёт коррекцию, зажатую `max_correction = 0.25` → упор за ~20 мс.

Подтверждение обратным: в ночном логе на ts 359214–360059 при живом RC со стиком в нуле `cmd_throttle` держится **ровно** `0.0444 = 0.01 × 4.44°` — одно применение коррекции, накопления нет. Накопление начинается ровно в момент, когда RC отваливается.

## Почему это важно

Failsafe отрабатывает, но **не мгновенно**: в дневном эпизоде на мотор успело уйти −0.41. Чем больше `slew_throttle` (в этом заезде доходил до 10/с), тем больше пролезает. При наклоне машины (руки, горка, погрузка в машину) знак и величина предсказуемы — газ в пол в сторону наклона.

## Что нужно

Основное — сделать так, чтобы вход стабилизации не был её собственным выходом. Варианты:

1. Хранить `persistent_` команду **источника** (до стабилизации) отдельно от применённой, и seed'ить тик из неё.
2. При `SelectControlSource() == false` явно обнулять `state.command` (или удерживать последнюю команду источника, а не последний выход пайплайна).

Дополнительно (defense-in-depth): `PitchCompensator` — коррекция должна вычисляться от *базовой* команды, а не аккумулироваться; стоит рассмотреть гейт по `|throttle_source| > 0` либо по скорости.

Отдельно, но не про этот баг: у `SlipAngleController::Process` действительно нет low-speed гейта, в отличие от `YawRateController` (FW-R17, `kMinStabSpeedMs = 0.2`) и `OversteerGuard` (`kMinSpeedMs = 0.5`). Актуально для Drift, где `slip_angle_active = true`.

Источник: [LOS-213](Archive-LOS-213) (заезды 02.08.26).

## Связанные задачи

- Связаны: [LOS-213](Archive-LOS-213)
