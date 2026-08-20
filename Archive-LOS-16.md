# LOS-16 — Firmware: Autonomous test drive modes (circle, acceleration) + WiFi heartbeat

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-16/firmware-autonomous-test-drive-modes-circle-acceleration-wifi).

## Сведения

- Статус: завершена
- Завершена: 2026-08-17
- Проект Linear: RC car
- Метки: Feature

## Описание

## Автономные тестовые режимы

* **Круг (постоянный):** макс. поворот + медленный газ — для настройки EKF/slip angle
* **Круг с нарастанием газа:** для определения предела сцепления
* **Максимальное ускорение:** полный газ N секунд — для калибровки `forward_accel` и EKF

## Критичная зависимость: WiFi heartbeat

Failsafe срабатывает через **250 мс** — автономный режим будет остановлен при потере WiFi-команд.

Необходимо:

* **WiFi heartbeat из Web UI** — пока UI открыт, отправлять keepalive каждые ~100 мс
* **Кнопка аварийной остановки** в UI (немедленная отмена автономного режима)
* **Таймер максимальной длительности** автономного теста (например, 30 секунд)
* **Не ослаблять failsafe** — 250 мс таймаут остаётся, heartbeat не даёт ему сработать

## Телеметрия для тестовых прогонов

Увеличить ring buffer: 5000 → 50 000 фреймов (400 КБ → 3.6 МБ, ~41 мин записи). PSRAM 16 МБ позволяет.

**Зависимости:** heartbeat + failsafe доработка.

**Источник:** `projects/rc_vehicle/docs/improvement_ideas.md` — идея №2
