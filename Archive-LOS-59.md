# LOS-59 — fix(deploy): config-service не заведён в прод-деплой (миграции/RBAC не приедут на прод)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-59/fixdeploy-config-service-ne-zavedyon-v-prod-deploj-migraciirbac-ne).

## Сведения

- Статус: завершена
- Завершена: 2026-07-07
- Проект Linear: Bartini
- Метки: Bug

## Описание

## Root cause (уточнён при разборе — не то, что в исходном тикете)

Изначально подозревали «новые миграции не попадают в Docker-образ». Разбор показал иначе:

* `docker compose build config-service/auth-service` **корректно** кладёт миграции в образ (свежий образ содержит `003_config_rbac.sql`); CI (`docker/build-push-action`) собирает из чистого checkout → миграция будет в образе.
* Локальный симптом «контейнер без 003» — артефакт `docker compose up -d --build` (контейнер не пересоздавался), **не** деплой-блокер.

**Реальный блокер:** config-service эпик не был заведён в прод-деплой. <issue id="e156bef6-4a03-43ee-898d-731cb931f712" href="https://linear.app/lostpointer/issue/LOS-53/config-service-dobavit-v-docker-compose-servis-migraciya-healthcheck">LOS-53</issue> добавил config-service только в dev `docker-compose.yml`. В `docker-compose.prod.yml` нет ни config-service, ни migrate-сервисов; в build-матрице CI нет config-service; в Terraform нет config_db. → На проде config-service не деплоится, миграция 003 не применяется, RBAC config-service (<issue id="f45b9abf-359a-4a95-870e-d05fd75c9c7a" href="https://linear.app/lostpointer/issue/LOS-55/config-service-rbac-roli-viewer-editor-operator-admin">LOS-55</issue>) не работает.

## Исправлено (PR #203)

* **CI** `deploy.yml`: config-service в build-матрице.
* **Prod compose**: config-service + one-shot `config-migrate`/`auth-migrate` (auth-migrate накатывает 003); depends_on-обвязка; auth-proxy `TARGET_CONFIG_SERVICE_URL`.
* **Terraform**: config_user + config_db (pgcrypto), `pg_config_db_password`, output, tfvars.example.
* **env.production.example** + **docs/deployment-yandex-cloud.md**.

## Проверки

* `terraform validate` — Success
* `docker compose -f docker-compose.prod.yml config` — валидно
* `deploy.yml` — YAML валиден
* Финальная проверка — на реальном деплое по тегу `v*` (логи migrate, доступность `/api/config-service/*`, появление config-ролей).

## Связанные pull request и материалы

- [fix(deploy): LOS-59 — wire config-service into production deploy](https://github.com/DafeCpp/product_dev_course/pull/203)

## Связанные задачи / продолжение

- LOS-55 — config-service: RBAC — роли viewer / editor / operator / admin
- LOS-58 — test(e2e): сквозное тестирование config-service через стек (Playwright)
- LOS-101 — config-service: миграция anyOf-схемы для config_type=qos (убрать ручной curl-патч)

