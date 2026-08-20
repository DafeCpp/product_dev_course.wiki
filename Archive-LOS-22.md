# LOS-22 — FW-R23: Dangling config pointer in yaw/pitch/slip/oversteer controllers (active UB at 500 Hz)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-22/fw-r23-dangling-config-pointer-in-yawpitchslipoversteer-controllers).

## Сведения

- Статус: завершена
- Завершена: 2026-07-26
- Проект Linear: RC car
- Метки: Bug

## Описание

## Контекст

Латентная часть FW-R21: тот же дефект висячего указателя, но в четырёх контроллерах стабилизации (yaw/pitch/slip/oversteer). Вынесен отдельным PR.

## Корневая причина

`vehicle_control_unified_init.cpp` создаёт локальную копию конфига и раздаёт её адрес всем контроллерам. После выхода из init-функции все `cfg_` — **висячие** (UB). Все четыре `Process()` **разыменовывают** `cfg_` **каждый тик** на 500 Гц — чтение с освобождённого стека.

«Работало» только потому что boot-конфиг случайно уцелевал на стеке. При этом рантайм-правки `steer_to_yaw_rate_dps`, `adaptive`, `pitch_comp`, порогов oversteer **не применялись** — заморожены на boot.

## Решение

Контроллеры больше не хранят `cfg_`. Конфиг приходит в `Process()` аргументом — живой per-tick снимок `stab_cfg_` из control loop (как уже делает `UpdateWeights`).

## Статус

Host-тесты зелёные (817 тестов). **Ожидает проверки на железе.**

## Критерии приёмки (остаток)

- [ ] Железо: рантайм-правка `steer_to_yaw_rate_dps`/порогов oversteer применяется без перезагрузки.

**Файлы:** `common/stabilization_pipeline.cpp/.hpp`, `common/vehicle_control_unified_init.cpp`, `common/control_loop_processor.cpp`

## Комментарии

**Иван Хохлов, 2026-07-26:** Закрыто по решению владельца: устранён висячий указатель, конфиг передаётся в контроллеры актуальным снимком на каждом тике. Проверка runtime-правок на железе остаётся эксплуатационной валидацией.
