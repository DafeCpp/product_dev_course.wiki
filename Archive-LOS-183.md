# LOS-183 — release: выкатка Portal после завершения Playwright-тестирования

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-183/release-vykatka-portal-posle-zaversheniya-playwright-testirovaniya).

## Сведения

- Статус: отменена
- Отменена: 2026-08-20
- Проект Linear: Bartini
- Метки: Feature

## Описание

## Цель

Выкатить изменения Portal в целевое окружение после завершения и успешного прогона задачи LOS-182.

## Предусловие

Задача заблокирована до завершения Playwright E2E-покрытия и обновления `docs/manual-testing` в LOS-182.

## План

* Проверить зелёный CI и результаты Playwright.
* Убедиться, что найденные в ходе тестирования дефекты закрыты или согласованы.
* Проверить миграции и конфигурацию целевого окружения.
* Выполнить выкатку Portal и связанных изменений.
* Проверить health endpoints, авторизацию, основные защищённые маршруты и smoke happy path после релиза.
* Зафиксировать версию/коммит, окружение, время выкладки и результаты post-deploy проверки.

## Критерии приёмки

* Релиз успешно выкачен без ошибок миграций и запуска сервисов.
* Post-deploy smoke проходит.
* Результаты проверки и ссылки на логи/CI добавлены в задачу.
* При регрессии заведены отдельные bug-задачи.

## Статус на момент отмены (2026-07-18)

**Сделано:**
- Все блокеры (LOS-190, LOS-191, LOS-192, LOS-193, LOS-131, LOS-182) закрыты, `develop` зелёный на CI.
- `develop` → `main` слиты (merge commit `dd33139`, затем hotfix `a748092`), тег **v1.4.0** создан на `a748092`.
- Найден и исправлен латентный баг CI: build context `experiment-portal` в `deploy.yml` не совпадал с Dockerfile после перехода на npm workspaces (LOS-210, Done).
- Релизный прогон — все тесты зелёные, все образы (включая experiment-portal) собраны и запушены в Container Registry под тегом `v1.4.0`.

**Заблокировано (не код, инфраструктура):**
- **LOS-211** — Terraform для `config_db`/`script_db`/Object Storage ещё не применён к реальной инфре; `.env` на VM не содержит переменных для config-service client, Redis, S3, script-service.
- **LOS-212** — production доступен только по IP/HTTP; `COOKIE_SECURE=true`, обязательный `COOKIE_DOMAIN` и `artifacts_cors_allowed_origins` не заработают без домена.

Задача провисела в Todo/In Progress с 2026-07-15 по 2026-08-20 в ожидании домена и Terraform apply и была отменена без выкатки.

## Связанные задачи

- Блокировали: LOS-211, LOS-212, LOS-191, LOS-131, LOS-182
- Связаны: LOS-192, LOS-210, LOS-193, LOS-190
