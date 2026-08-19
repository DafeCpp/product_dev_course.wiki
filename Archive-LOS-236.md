# LOS-236 — Спайк: аппаратный референс скорости для EKF (DShot/eRPM vs холл vs optical flow)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-236/spajk-apparatnyj-referens-skorosti-dlya-ekf-dshoterpm-vs-holl-vs).

## Сведения

- Статус: завершена
- Завершена: 2026-07-22
- Проект Linear: RC car

## Описание

## Контекст

<issue id="78bdb6a0-8527-4b65-b317-63dd4da0b2b8" href="https://linear.app/lostpointer/issue/LOS-233/ekf-yakor-skorosti-bez-zupt-motor-modelenkoder-guard-na-rashodimost">LOS-233</issue> закрывает расходимость EKF софтом (мотор-модель + NHC + guard), но это открытый контур: модель `v≈gain·throttle` не знает про горку/пробуксовку/ветер. Радикально и надолго проблему снимает **независимый датчик скорости**. Сейчас HAL строго open-loop: только `ReadImu/ReadMag/GetRc/SetPwm`, никакого `ReadWheelSpeed`.

## Задача (исследование)

Сравнить кандидатов на аппаратный референс продольной скорости и дать рекомендацию + оценку интеграции:

1. **ESC-телеметрия (bidirectional DShot / BLHeli32 eRPM).** eRPM → скорость через передаточное число и диаметр колеса. Плюс: без доп. проводки (по сигнальной линии). Минус: нужен brushless + BLHeli32-совместимый ESC. **Проверить, какой ESC/мотор реально стоит** — сейчас управление обычным servo-PWM через RP2040/STM32, возможно brushed без телеметрии.
2. **Колёсный энкодер / холл-датчик на валу.** Точно и дёшево, но механическая доработка (магниты + датчик), новый GPIO/таймер-каптур на ESP32.
3. **Optical flow (PMW3901 / аналоги).** IMU-независимая скорость относительно земли по обеим осям. Минус: чувствителен к поверхности/высоте/освещению, ещё один SPI-сенсор + драйвер.

## Выхлоп

* Матрица «точность / стоимость / доработка HW / сложность драйвера» по трём вариантам.
* Расширение HAL (`VehicleControlPlatform::ReadWheelSpeed()` или аналог) — эскиз интерфейса.
* Как выбранный референс встраивается в EKF как measurement-update (переиспользует `UpdateSpeed` из <issue id="78bdb6a0-8527-4b65-b317-63dd4da0b2b8" href="https://linear.app/lostpointer/issue/LOS-233/ekf-yakor-skorosti-bez-zupt-motor-modelenkoder-guard-na-rashodimost">LOS-233</issue>).

Приоритет ниже <issue id="78bdb6a0-8527-4b65-b317-63dd4da0b2b8" href="https://linear.app/lostpointer/issue/LOS-233/ekf-yakor-skorosti-bez-zupt-motor-modelenkoder-guard-na-rashodimost">LOS-233</issue> (софт-база нужна в любом случае).

## Связанные pull request и материалы

- [docs(rc): спайк LOS-236 — аппаратный референс скорости для EKF](https://github.com/DafeCpp/product_dev_course/pull/285)

## Связанные задачи / продолжение

- LOS-233 — EKF: якорь скорости без ZUPT (мотор-модель/энкодер) + guard на расходимость
- LOS-28 — FW-S3 (spike): EKF speed reliability — vx drift, vx_var up to 193, kids speed limit
- LOS-240 — EKF grav-comp: тангаж/крен для компенсации гравитации — из источника, независимого от акселерометра
- LOS-239 — Закупка компонентов для холл-датчика скорости
- LOS-237 — Спайк: оценить GNSS как абсолютный референс скорости/позиции для EKF

