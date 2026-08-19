# LOS-53 — config-service: добавить в docker-compose (сервис + миграция + healthcheck)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-53/config-service-dobavit-v-docker-compose-servis-migraciya-healthcheck).

## Сведения

- Статус: завершена
- Завершена: 2026-06-23
- Проект Linear: Bartini

## Описание

## Контекст

Config-service (порт 8005) реализован и смержен (PR #57), но в `docker-compose.yml` отсутствует — `make dev-status` его не показывает. Auth-proxy уже настроен на `http://config-service:8005` (<issue id="d12990b4-a81d-46da-8ea7-1479fa5f08f3" href="https://linear.app/lostpointer/issue/LOS-48/config-service-routing-v-auth-proxy-po-adr-09">LOS-48</issue>), но хост не резолвится пока сервис не добавлен в compose.

## Задача

1. `docker-compose.yml` — добавить два сервиса:
   * `config-migrate` (one-shot, depends on postgres) — запускает SQL-миграции
   * `config-service` (порт 8005, depends on config-migrate + postgres + redis) — основной сервис
2. **Healthcheck** — `GET /health` → 200, как у остальных сервисов
3. **ENV-переменные** — `DATABASE_URL`, `REDIS_URL`, `SECRET_KEY` и остальные из `config-service/env.example`
4. `.env.example` **/** `.env.docker.example` — добавить блок переменных для config-service
5. `Makefile` — добавить `config-migrate` цель (по аналогии с `auth-migrate`, `experiment-migrate`)
6. `scripts/init-db.sql` (или аналог) — убедиться что `config_db` создаётся при первом поднятии

## Definition of Done

* `make dev-up` поднимает config-service, он виден в `make dev-status` как healthy
* `curl http://localhost:8005/health` → 200
* `curl http://localhost:8080/api/config-service/v1/configs` через auth-proxy → доходит до сервиса (не 502)
* `make config-migrate` работает отдельно

## Связанные pull request и материалы

- [chore(infra): LOS-53 — wire config-service into docker-compose and env](https://github.com/DafeCpp/product_dev_course/pull/199)

## Связанные задачи / продолжение

- LOS-48 — config-service: роутинг в auth-proxy по ADR-09
- LOS-58 — test(e2e): сквозное тестирование config-service через стек (Playwright)

