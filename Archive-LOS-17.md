# LOS-17 — Firmware: Kids mode throttle limiting by forward_accel (IMU-based, battery-independent)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-17/firmware-kids-mode-throttle-limiting-by-forward-accel-imu-based).

## Сведения

- Статус: завершена
- Завершена: 2026-07-26
- Проект Linear: RC car
- Метки: Feature

## Описание

## Проблема

Текущий Kids Mode ограничивает throttle PWM, но при разном заряде батареи одно и то же PWM даёт разную скорость — режим ненадёжен. EKF `speed_ms` без энкодеров дрейфует и ниже 0.3 м/с возвращает 0, поэтому полноценное ограничение по скорости недоступно.

## Промежуточное решение

Ограничение по **forward_accel** (IMU, не дрейфует): если ускорение превышает порог, throttle PWM автоматически снижается.

* Не гарантирует точную скорость, но ограничивает динамику разгона независимо от заряда батареи
* IMU уже есть, дополнительного оборудования не требуется

## Полноценное ограничение по скорости

Требует энкодера/датчиков Холла (sensored brushless motor). Реализовать после апгрейда платформы.

**Зависимости:** ограничение по accel — нет (IMU есть); ограничение по speed — энкодер.

**Источник:** `projects/rc_vehicle/docs/improvement_ideas.md` — идея №3

## Комментарии

**Иван Хохлов, 2026-07-26:** Закрыто после аудита: IMU-based acceleration limiter в Kids Mode реализован и покрыт unit-тестами.
