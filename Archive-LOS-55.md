# LOS-55 — config-service: RBAC — роли viewer / editor / operator / admin

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-55/config-service-rbac-roli-viewer-editor-operator-admin).

## Сведения

- Статус: завершена
- Завершена: 2026-06-24
- Проект Linear: Bartini

## Описание

## PR

<pull-request id="801063f3-9d98-4e41-a164-b0415bae80a8" href="https://linear.app/lostpointer/review/featrbac-los-55-config-service-roles-viewereditoroperatoradmin-f38089b5837f">DafeCpp/product_dev_course#201</pull-request>

## Реализация

**Уточнение по ходу работы:** config-service уже проверял fine-grained permissions на роутах, но auth-service засеял другой словарь (`configs.read/write/publish`) — из-за рассинхрона non-superadmin не мог работать с сервисом. Поэтому роли реализованы как бандлы прав в **auth-service (RBAC v2)**, а не локальным `require_config_role` middleware (как в исходном описании). Legacy-права заменены на fine-grained.

## Матрица ролей (встроенные, system-scope)

| Роль | Права |
| -- | -- |
| `config_viewer` | `configs.view` |
| `config_editor` | `configs.view` + create/update/delete |
| `config_operator` | `configs.view` + activate/rollback |
| `config_admin` | всё + `configs.schemas.manage` + `configs.sensitive.read` |

**4 глаза:** editor пишет черновики, но не активирует; operator активирует/откатывает, но не редактирует. superadmin обходит всё.

## Что сделано

**auth-service**

* `migrations/003_config_rbac.sql`: удаляет legacy `configs.read/write/publish`, заводит 8 fine-grained прав + 4 встроенные роли, перенацеливает роль `operator`.
* `CONFIG_*_ROLE_ID` константы; обновлены тест-фикстуры.

**config-service**

* Security-фикс: `GET /schemas`, `/schemas/{type}`, `/schemas/{type}/history` теперь требуют `configs.view` (раньше — любой авторизованный).
* `test_api_configs_rbac.py`: 10 тестов (матрица, 4-eyes, superadmin bypass, регресс на дыру).

**OpenAPI / Docs**

* `securitySchemes` + `x-required-permission` на каждой операции + таблица ролей.
* Секция «Roles & Permissions» в consumer-guide.

## Проверки

* config-service: 111 passed, mypy clean
* auth-service: 234 unit passed
* auth-proxy: уже стрипает client `X-User-*` и инжектит `X-User-System-Permissions` для `/api/config-service/*` (верифицировано)

## ⚠️ Migration note

Миграция 003 меняет встроенную роль `operator` — после `make auth-migrate` пользователям сменится набор config-прав (смысл тот же).

## Связанные pull request и материалы

- [feat(rbac): LOS-55 — config-service roles viewer/editor/operator/admin](https://github.com/DafeCpp/product_dev_course/pull/201)

## Связанные задачи / продолжение

- LOS-48 — config-service: роутинг в auth-proxy по ADR-09
- LOS-59 — fix(deploy): config-service не заведён в прод-деплой (миграции/RBAC не приедут на прод)
- LOS-58 — test(e2e): сквозное тестирование config-service через стек (Playwright)
- LOS-57 — feat(frontend): UI управления конфигами (config-service)

