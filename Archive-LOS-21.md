# LOS-21 — FW-R22: Steering stab oscillates in reverse — wrong feedback sign in YawRateController

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-21/fw-r22-steering-stab-oscillates-in-reverse-wrong-feedback-sign-in).

## Сведения

- Статус: завершена
- Завершена: 2026-07-26
- Проект Linear: RC car
- Метки: Bug

## Описание

## Симптом

При движении **назад** колёса сами дёргаются влево-вправо без ввода со стороны водителя.

Подтверждено телеметрией (17_06, оба лога): в реверсе `corr(injected_steer, yaw_rate) = −0.54`, 199 смен знака руля за поездку normal-лога — источник автоколебаний = yaw-rate стабилизатор.

## Корневая причина

`YawRateController::Process` зашит под движение **вперёд**: в реверсе связь «руль→рыскание» инвертируется. При `steering≈0` → PID добавляет руль, чтобы погасить вращение, но в реверсе этот руль усиливает вращение → **положительная обратная связь** → автоколебания.

Гейт `kMinStabSpeedMs` проверяет **модуль** скорости, не направление.

## Решение

Гейтить yaw-rate стабилизацию по направлению движения. В реверсе — `pid_.Reset(); return;`. Источник направления — знак `cmd_throttle` (EKF `vx` ненадёжен: `vx_var` до 193 в логах).

## Статус

Host-тесты зелёные (816 тестов). SIL-регресс добавлен (`sim/tests/test_r22_reverse_steer.py`). **Ожидает проверки на железе.**

## Критерии приёмки (остаток)

- [ ] Железо/реплей: в реверсе `cmd_steering == rc_steering` (нет впрыска), дёрганье руля исчезает; форвард-стабилизация не изменилась.

**Файлы:** `common/stabilization_pipeline.cpp` (YawRateController::Process)
