# LOS-31 — FW-S2.3: Scenario replay asserts on golden episodes (tilt, failsafe, oversteer, reverse)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-31/fw-s23-scenario-replay-asserts-on-golden-episodes-tilt-failsafe).

## Сведения

- Статус: завершена
- Завершена: 2026-08-18
- Проект Linear: RC car
- Метки: Research

## Описание

## Зачем

FW-S2.2 (replay harness) ловит грубые поломки через инварианты. Этот шаг добавляет **поведенческие** ассерты на реальных эпизодах — превращает найденные баги в регрессии без железа.

## Сценарные ассерты (допуски, не точные float)

* **Наклон \~20°** → `heading_deg` (PCA) стабилен, σ ниже порога (FW-R3, FW-R14)
* **Failsafe-эпизод** → нейтраль PWM (FW-R1)
* **Занос** → `oversteer_active` срабатывает корректно (FW-R2)
* **Прямая** → курс не дрейфит сверх порога
* **Задний ход** → руль не осциллирует без ввода (FW-R22)

Golden-вырезки нарезать по `test_marker`/`drive_mode`. Каждый кейс — отдельный pytest с провенансом (дата, сценарий).

## Критерии приёмки

- [ ] ≥3 сценарных кейса на реальных вырезках, зелёные в pytest
- [ ] Ассерты устойчивы к мелким правкам фильтров (допуски, не точные числа)
- [ ] У каждой фикстуры записан провенанс

**Зависит от:** FW-S2.2 (replay harness — завершён)

**Файлы:** `firmware/sim/tests/`, `tests/fixtures/rides/`
