# LOS-51 — config-service: Phase 3 — доки потребителей, алерты Grafana, security audit

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-51/config-service-phase-3-doki-potrebitelej-alerty-grafana-security-audit).

## Сведения

- Статус: завершена
- Завершена: 2026-06-23

## Описание

## PR

<pull-request id="416c4233-2e29-48b2-ab3c-2820b3a7e316" href="https://linear.app/lostpointer/review/fixconfig-service-los-51-security-audit-prometheus-alerts-consumer-d9c75f899825">DafeCpp/product_dev_course#200</pull-request>

## Что сделано

**Security fix:** `GET /api/v1/config/{config_id}/history` возвращал `value` без проверки `is_sensitive` — утечка чувствительных данных в истории изменений.

Исправление:

* `ConfigHistory` модель получила поле `is_sensitive: bool`
* `HistoryRepository` запросы JOIN с таблицей `configs` для получения флага
* Route handler: `"value": "***" if h.is_sensitive and not can_read_sensitive else h.value`
* 4 новых integration-теста в `test_api_sensitive.py`

**Prometheus:** добавлен scrape job для `config-service` (порт 8005)

**Alerts:** новая группа `config_service`:

* `ConfigPropagationLagHigh` — p95 > 30s за 5 минут
* `ConfigBulkNoSuccessful200` — только 304 за 10 минут
* `ConfigSchemaViolationsHigh` — >0.1/s нарушений схемы
* `ConfigCompatRejectionHigh` — >0.05/s отклонений совместимости
* `ConfigIdempotencyConflicts` — конфликты idempotency key
* `ConfigOptimisticLockConflictsHigh` — >0.1/s конфликтов версий

**Документация:** `docs/config-service-consumer-guide.md` — руководство по интеграции с config-service (ConfigClient, QoS-паттерн, ENV-override, fallback, sensitive values, observability)

## Связанные pull request и материалы

- [fix(config-service): LOS-51 — security audit, Prometheus alerts, consumer docs](https://github.com/DafeCpp/product_dev_course/pull/200)

## Связанные задачи / продолжение

- LOS-130 — config-service: аудит всех эндпоинтов на утечку sensitive-значений (после LOS-51/LOS-121/LOS-122)
- LOS-121 — config-service: history redact по текущему is_sensitive конфига, а не по значению на момент записи
- LOS-58 — test(e2e): сквозное тестирование config-service через стек (Playwright)

