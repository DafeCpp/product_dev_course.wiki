# LOS-168 — RC vehicle: исправить торможение при движении назад

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-168/rc-vehicle-ispravit-tormozhenie-pri-dvizhenii-nazad).

## Сведения

- Статус: завершена
- Завершена: 2026-08-17
- Проект Linear: RC car

## Описание

## Контекст

Вынесено из удаляемого `projects/rc_vehicle/docs/improvement_ideas.md` (раздел 4).

## Проблема

В режиме торможения при движении назад машина может продолжать ускоряться вместо замедления.

## Что проверить

* Логику `brake_slew_multiplier` и знак throttle при отрицательной скорости.
* Взаимодействие `control_loop_processor.cpp` и `kids_mode_processor.cpp`.
* Переход ESC через нейтраль перед обратным PWM, если это требуется конкретным ESC.
* Поведение coast/brake/reverse на реальном устройстве с телеметрией.

## Готово, когда

* При отпускании газа в реверсе скорость уменьшается.
* Coast и Brake имеют предсказуемое различимое поведение.
* Есть regression-тест или воспроизводимый hardware test case.

## Связанные задачи

- Связаны: [LOS-161](Archive-LOS-161)
