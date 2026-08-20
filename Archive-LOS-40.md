# LOS-40 — FW-R19: Config snapshot as event in telemetry (stab params at run start/change)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-40/fw-r19-config-snapshot-as-event-in-telemetry-stab-params-at-run).

## Сведения

- Статус: завершена
- Завершена: 2026-08-02
- Проект Linear: RC car
- Метки: Feature

## Описание

## Контекст

После FW-R18 (`drive_mode`/`stab_enabled` в каждом кадре) остаётся проблема: полные параметры стабилизации (PID/slew/kids-лимиты/madgwick/lpf/…) не видны в логе. Класть их в каждый сэмпл нерационально (десятки float × 60000 кадров в PSRAM).

## Решение

Снапшот параметров **событием** при старте и при каждом изменении конфига:

* Записать конфиг один раз в начале лог-сессии (или при `set_stab_config`)
* Колонки `event_*` в CSV уже зарезервированы в текущем формате

## Задача

- [ ] Определить формат события конфига в телеметрии (отдельный event-кадр или side-channel)
- [ ] Записывать снапшот `StabilizationConfig` при старте лога и при изменении
- [ ] Отразить в Python-парсере и CSV-экспорте

**Связанные:** FW-R18 (PR #168)

## Связанные задачи

- Связаны: [LOS-286](Archive-LOS-286), [LOS-284](Archive-LOS-284), [LOS-285](Archive-LOS-285), [LOS-213](Archive-LOS-213), [LOS-230](Archive-LOS-230)
