# LOS-101 — config-service: миграция anyOf-схемы для config_type=qos (убрать ручной curl-патч)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-101/config-service-migraciya-anyof-shemy-dlya-config-typeqos-ubrat-ruchnoj).

## Сведения

- Статус: завершена
- Завершена: 2026-07-08
- Проект Linear: Bartini

## Описание

Найдено при ревью PR #210 (закрыт как дубликат #209).

## Проблема

Сидовая qos-схема в `config-service/migrations/002_seed_schemas.sql` требует `__default__` с полями `timeout_ms`/`retries` (`additionalProperties: false` внутри `$defs/qosSettings`). Реальные payload-ы, которые пишут сервисы и UI «Rate Limits & QoS», под неё **не проходят валидацию**:

* `auth_qos`: `{access_token_ttl_sec, refresh_token_ttl_sec}` (<issue id="2bffd094-cf82-43e1-a9c0-bcc405b57d4b" href="https://linear.app/lostpointer/issue/LOS-61/auth-service-qos-konfigi-cherez-config-service-rate-limit-loginrefresh">LOS-61</issue>)
* experiment QoS: `{rate_limit_max_requests, downstream_timeout_seconds}` (<issue id="e50e7a6b-d523-4d4a-86cc-f6d4a07d7592" href="https://linear.app/lostpointer/issue/LOS-62/experiment-service-qos-konfigi-cherez-config-service-rate-limit-batch">LOS-62</issue>)

В описании PR #210 это было отмечено как prerequisite: «патч JSON Schema через curl на /api/v1/schemas/qos с anyOf-схемой» — **ручной шаг, в репозиторий не попал**. На свежем окружении (`make dev-clean`, прод-деплой) QoS-страница и PUT-конфиги падают на валидации, пока патч не применён руками. Тот же класс проблем, что <issue id="7a93ce86-6b8c-4f6e-bf0e-690aee4d016f" href="https://linear.app/lostpointer/issue/LOS-59/fixdeploy-config-service-ne-zavedyon-v-prod-deploj-migraciirbac-ne">LOS-59</issue> (config-service не был заведён в прод-деплой).

## Что сделать

1. Миграция `003_update_qos_schema.sql`: новая версия qos-схемы (anyOf по формам auth_qos / experiment / telemetry, либо ослабленная общая), старую версию деактивировать (`is_active=false`), по паттерну версионирования `config_schemas`
2. Проверить на свежей БД: `make dev-clean && make dev-up` → PUT `auth_qos` и experiment QoS проходят валидацию, QoS-страница UI работает без ручных шагов
3. Если curl-патч уже применялся на живых окружениях — миграция должна быть идемпотентна к этому состоянию

Связано: <issue id="6b52cb77-b972-4624-bf46-65b387f787a3" href="https://linear.app/lostpointer/issue/LOS-100/bugtelemetry-ingest-dinamicheskie-spool-flush-timeout-ws-max-message">LOS-100</issue> (инертные динамические поля — фиксить рядом), <issue id="fc6c4701-506c-4909-bd00-91d48df0e894" href="https://linear.app/lostpointer/issue/LOS-65/arch-sdelat-otdelnuyu-starnicu-nastrojki-rate-limit-i-produmat">LOS-65</issue> (UI, влит через #209).

## Связанные pull request и материалы

- [fix(config-service): LOS-101 — миграция qos-схемы принимает реальные payload-ы сервисов](https://github.com/DafeCpp/product_dev_course/pull/212)

## Связанные задачи / продолжение

- LOS-59 — fix(deploy): config-service не заведён в прод-деплой (миграции/RBAC не приедут на прод)
- LOS-65 — arch: сделать отдельную старницу настройки rate-limit и продумать настройку совместно с qos
- LOS-61 — auth-service: QoS-конфиги через config-service (rate-limit login/refresh, TTL токенов)
- LOS-62 — experiment-service: QoS-конфиги через config-service (rate-limit, batch limit, downstream timeouts)
- LOS-100 — bug(telemetry-ingest): динамические spool_flush_timeout / ws_max_message_bytes не читаются потребителями (LOS-63 инертна)

