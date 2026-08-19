# LOS-65 — arch: сделать отдельную старницу настройки rate-limit и продумать настройку совместно с qos

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-65/arch-sdelat-otdelnuyu-starnicu-nastrojki-rate-limit-i-produmat).

## Сведения

- Статус: завершена
- Завершена: 2026-07-08
- Проект Linear: Bartini

## Описание

arch: сделать отдельную страницу настройки rate-limit и продумать настройку совместно с qos

## Реализовано (LOS-65)

* ✅ Отдельная страница /admin/rate-limits в experiment-portal
* ✅ Три типизированные формы (Auth QoS, Experiment QoS, Telemetry rate-limits)
* ✅ Dry-run preview с валидацией через JSON Schema
* ✅ Навигация и гейтинг доступа через usePermissions
* ✅ Unit-тесты (6/6 passing)
* ✅ PR #210: [https://github.com/DafeCpp/product_dev_course/pull/210](<https://github.com/DafeCpp/product_dev_course/pull/210>)

## Prerequisite

⚠️ Backend: нужен патч JSON Schema для config_type=qos (применить через PUT /api/v1/schemas/qos с anyOf-поддержкой трёх плоских форм)

## На будущее

* Per-project rate-limit scoping
* Возможное объединение QoS и rate-limit в один config_type

## Связанные

* LOS-56 (epic)
* LOS-61, LOS-62, LOS-63 (backend реализация)
* LOS-64 (архитектурный review)

## Связанные pull request и материалы

- [feat(experiment-portal): LOS-65 — Rate Limits & QoS UI](https://github.com/DafeCpp/product_dev_course/pull/210)

## Связанные задачи / продолжение

- LOS-100 — bug(telemetry-ingest): динамические spool_flush_timeout / ws_max_message_bytes не читаются потребителями (LOS-63 инертна)
- LOS-115 — telemetry-ingest: инструментарий нагрузочного тестирования (генератор нагрузки, метрики, целевые SLA)
- LOS-114 — telemetry-ingest: переход rate-limit на token bucket вместо fixed-window
- LOS-113 — telemetry-ingest: перенос rate-limit конфига/счётчиков в Redis
- LOS-101 — config-service: миграция anyOf-схемы для config_type=qos (убрать ручной curl-патч)

