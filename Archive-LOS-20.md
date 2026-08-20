# LOS-20 — FW-R21: Kids Mode limits not applied — dangling config pointer in KidsModeProcessor

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-20/fw-r21-kids-mode-limits-not-applied-dangling-config-pointer-in).

## Сведения

- Статус: завершена
- Завершена: 2026-07-23
- Проект Linear: RC car
- Метки: Bug

## Описание

## Симптом

В детском режиме (Kids) ограничения скорости не работают: машина разгоняется как без лимитов. Подтверждено телеметрией `telemetry_log_kids_test_17_06.csv`:

* `rc_throttle == cmd_throttle` в **100%** кадров (2842/2842) — `KidsModeProcessor::Process()` не тронул команду
* `cmd_throttle` превышал кап Child 0.30 в 127 кадрах (до +0.464)
* `speed_ms` превышал 1.0 м/с в 148 кадрах (макс 1.55)

## Корневая причина

`vehicle_control_unified_init.cpp:155-161` создаёт **локальную** копию конфига и раздаёт её адрес в `KidsModeProcessor::Init` → `cfg_ = &cfg`. После выхода из init-функции `cfg` уничтожается → `cfg_` **висячий** (UB). `Process()` в самом начале читает `cfg_->mode` из висячего/устаревшего снимка → `IsActive()` = false → **ранний выход** → не применяется ничего.

## Статус

Host-тесты зелёные (814 тестов), фикс готов. **Ожидает проверки на железе.**

## Критерии приёмки (остаток)

- [ ] Железо: выбрать Kids, проверить что машина держит `throttle_limit`; телеметрия `kids_mode.throttle_limit` соответствует активному пресету.

## Связанные

FW-R23 (тот же класс дефекта у 4 контроллеров), FW-R15, FW-RF5

**Файлы:** `common/vehicle_control_unified_init.cpp`, `common/kids_mode_processor.cpp`, `common/control_loop_processor.cpp`

## Связанные задачи

- Связаны: LOS-171
