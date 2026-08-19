# LOS-122 — config-service: lifecycle-эндпоинты (activate/deactivate/rollback) не редактируют чувствительные значения

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-122/config-service-lifecycle-endpointy-activatedeactivaterollback-ne).

## Сведения

- Статус: завершена
- Завершена: 2026-07-15
- Проект Linear: Bartini
- Метки: Bug

## Описание

## Проблема

`configs.py:457` (activate), `:495` (deactivate), `:556` (rollback) — во всех трёх местах ответ строится как `_config_to_response(config, False)`, т.е. redact жёстко закодирован в `False`, вместо проверки `can_read_sensitive` (как в read/patch путях, см. строки 241–372: `can_read_sensitive = user.is_superadmin or "configs.sensitive.read" in user.system_permissions`).

Пользователь с `configs.activate`/`configs.rollback`, но без `configs.sensitive.read` (например, роль `config_operator`, добавленная в <issue id="f45b9abf-359a-4a95-870e-d05fd75c9c7a" href="https://linear.app/lostpointer/issue/LOS-55/config-service-rbac-roli-viewer-editor-operator-admin">LOS-55</issue>), получает полный секрет в ответе на activate/deactivate/rollback, хотя в list/get/history/patch видит `***`.

## Что сделать

Применить тот же паттерн `can_read_sensitive` / redact, что и в read/patch, во всех трёх lifecycle-эндпоинтах.

Найдено codex-review-ботом при ревью release-PR v1.3.0, подтверждено чтением кода — все три места (457/495/556) действительно жёстко передают `False`.

## Источник

[https://github.com/DafeCpp/product_dev_course/pull/228#discussion_r3566586214](<https://github.com/DafeCpp/product_dev_course/pull/228#discussion_r3566586214>)

## Связанные pull request и материалы

- [fix(config-service): redact sensitive lifecycle responses (LOS-122)](https://github.com/DafeCpp/product_dev_course/pull/242)

## Связанные задачи / продолжение

- LOS-130 — config-service: аудит всех эндпоинтов на утечку sensitive-значений (после LOS-51/LOS-121/LOS-122)

