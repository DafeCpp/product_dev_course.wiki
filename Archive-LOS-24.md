# LOS-24 — FW-RF8: Verify loop Hz on hardware after moving JSON build out of control loop

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-24/fw-rf8-verify-loop-hz-on-hardware-after-moving-json-build-out-of).

## Сведения

- Статус: завершена
- Завершена: 2026-08-17
- Проект Linear: RC car
- Метки: Improvement

## Описание

## Контекст

FW-RF8 вынесла построение JSON телеметрии из control loop (500 Гц) в отдельный `telem_sender_task` (Core 0). Код смержен, host-тесты и сборка esp32s3 зелёные.

## Что осталось

- [ ] Замер `DIAG: loop=… Hz` и джиттера **до/после** на железе — должно быть не хуже базелайна (не хуже ~355 Гц, в идеале ближе к 500).
- [ ] Подтверждение: при полностью отключённой/сломанной телеметрии управление не изменилось.

Связано с FW-R16: если после RF8 loop Hz не улучшился — диагностировать узкое место по PROF-метрикам.

**Файлы:** `common/control_loop_processor.cpp`, `common/control_components.cpp`, `esp32_common/websocket_server.cpp`
