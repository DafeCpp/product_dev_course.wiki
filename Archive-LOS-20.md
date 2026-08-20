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

## Комментарии

**Иван Хохлов, 2026-07-22:** проверить не закрывается ли другими задачами, если нет то перенести на Cycle 3

**Иван Хохлов, 2026-07-23:** Проверил текущее состояние кода на `main`/`los-220-self-test-detail` — фикс уже смержен и рабочий:

- `KidsModeProcessor` больше не хранит указатель `cfg_`: `Init()` принимает только `(ekf, imu)`, а `Process()`/`IsActive()` получают `const StabilizationConfig&` как аргумент на каждый вызов — висячего указателя больше нет.
- `vehicle_control_unified_init.cpp:156-165` явно документирует причину (FW-R23: контроллеры конфиг не хранят, получают живой снимок в `Process()` каждый тик).
- `control_loop_processor.cpp` снимает конфиг один раз за тик (`stab_cfg_`) и передаёт его по ссылке во все `Process()` без повторного `Init()`.
- Фикс — коммиты `8721b75` (PR #170, FW-R21) и `7c28c64` (PR #173, FW-R23 — тот же класс бага у yaw/pitch/slip/oversteer). Оба — предки текущего HEAD.
- Есть прямой регрессионный тест `KidsModeProcessorRuntimeSwitchTest.LimitsApplyAfterRuntimeSwitchToKids`, воспроизводящий именно этот сценарий.

Код-часть закрыта. Оставшийся пункт критериев приёмки (проверка на железе: throttle ограничивается, `kids_mode.throttle_limit` в телеметрии соответствует пресету) уже трекается отдельной задачей LOS-171. Закрываю этот тикет.

## Связанные задачи

- Связаны: LOS-171
