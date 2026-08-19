# LOS-78 — CI: релизный пайплайн тестирует не то, что деплоит (reusable workflow + единые версии)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-78/ci-reliznyj-pajplajn-testiruet-ne-to-chto-deploit-reusable-workflow).

## Сведения

- Статус: завершена
- Завершена: 2026-07-13
- Метки: Platform Infra: разобранные инциденты

## Описание

Два расхождения в `.github/workflows/deploy.yml`:

1. **Версии рантайма:** тесты в релизном пайплайне гоняются на Python 3.12 и Node 22, а образы собираются на `python:3.14-slim`, Makefile и `.nvmrc` требуют Python 3.14 / Node 24. Тесты не покрывают тот рантайм, который уезжает в прод.
2. **Покрытие сервисов:** перед релизом тестируются только auth-service, experiment-service и experiment-portal. telemetry-ingest-service, config-service, script-service и auth-proxy деплоятся без тестов. При этом в `backend-tests.yml` уже есть полная матрица — логика продублирована и разъехалась.

**Что сделать:**

* Вынести тестовые джобы из `backend-tests.yml` / `frontend-tests.yml` в reusable workflow (`workflow_call`).
* В `deploy.yml` вызывать их вместо собственных копий тестовых джобов.
* Выровнять версии Python/Node в CI с рантаймом образов (3.14 / 24), убрать хардкод версий в нескольких местах.

## Связанные pull request и материалы

- [Unify CI release test workflows](https://github.com/DafeCpp/product_dev_course/pull/232)
- [Unify release test workflows](https://github.com/DafeCpp/product_dev_course/pull/227)

