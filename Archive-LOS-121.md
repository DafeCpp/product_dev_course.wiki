# LOS-121 — config-service: history redact по текущему is_sensitive конфига, а не по значению на момент записи

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-121/config-service-history-redact-po-tekushemu-is-sensitive-konfiga-a-ne).

## Сведения

- Статус: завершена
- Завершена: 2026-07-15
- Проект Linear: Bartini
- Метки: Bug

## Описание

## Проблема

`HistoryRepository.get_by_version` / `list_by_config_id` (`config-service/src/config_service/repositories/history_repo.py:14-45`) джойнят `config_history` с `configs.is_sensitive` — берут **текущее** значение флага, а не то, что действовало на момент записи истории.

Если чувствительный конфиг позже патчат в `is_sensitive=false`, старые строки истории с секретом отдаются нередактированными любому пользователю с `configs.view`.

## Что сделать

Персистить `is_sensitive` в каждой строке `config_history` на момент записи и читать его оттуда, а не джойнить с текущим `configs.is_sensitive`.

## Контекст

Похожий класс бага уже чинили в <issue id="6ebe6d3a-3f48-4716-a913-b7ac93525813" href="https://linear.app/lostpointer/issue/LOS-51/config-service-phase-3-doki-potrebitelej-alerty-grafana-security-audit">LOS-51</issue> (history возвращал `value` вообще без проверки `is_sensitive`) — это рецидив той же категории; стоит добавить регрессионный тест на смену `is_sensitive` после записи истории.

Найдено codex-review-ботом при ревью release-PR v1.3.0, подтверждено чтением кода.

## Источник

[https://github.com/DafeCpp/product_dev_course/pull/228#discussion_r3566586209](<https://github.com/DafeCpp/product_dev_course/pull/228#discussion_r3566586209>)

## Связанные pull request и материалы

- [fix(config-service): snapshot sensitivity in history (LOS-121)](https://github.com/DafeCpp/product_dev_course/pull/243)

## Связанные задачи / продолжение

- LOS-51 — config-service: Phase 3 — доки потребителей, алерты Grafana, security audit
- LOS-130 — config-service: аудит всех эндпоинтов на утечку sensitive-значений (после LOS-51/LOS-121/LOS-122)

