# LOS-137 — deploy: pre-flight runtime env до остановки production stack

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-137/deploy-pre-flight-runtime-env-do-ostanovki-production-stack).

## Сведения

- Статус: завершена
- Завершена: 2026-07-13
- Проект Linear: Platform Infra
- Метки: Bug

## Описание

## Контекст

Corrective action по <issue id="7e3cb7b4-73db-47db-a90e-81633209e96b" href="https://linear.app/lostpointer/issue/LOS-132/incident-v131-config-service-doehal-v-prod-bez-terraform-bd-i-bez-env">LOS-132</issue>: config-service попал в production compose, но CONFIG_DATABASE_URL отсутствовал на VM. Compose подставил пустую строку, а деплой обнаружил проблему только после остановки работающего стека.

## Scope

* Добавить versioned runtime env contract для обязательных production-переменных.
* Проверять отсутствующие, пустые и оставленные шаблонные значения на VM.
* Выполнять pre-flight до первого `docker compose down`.
* Сделать ошибку диагностичной: вывести проблемные ключи без значений секретов.
* Исправить вводящий в заблуждение Terraform output `*_database_url` с литеральным `***`.
* Добавить production-wiring checklist: build/test, prod compose, migrate-job, Terraform DB/user/password, env delivery, proxy, health и diagnostics.
* Покрыть позитивными и негативными автоматическими тестами.

## Acceptance criteria

* Валидный production env проходит pre-flight.
* Отсутствующая, пустая или шаблонная обязательная переменная роняет deploy до остановки стека.
* Тест фиксирует порядок: validation находится раньше первого `docker compose down`.
* Сообщения об ошибках не раскрывают значения секретов.
* Terraform database URL outputs либо являются реально используемыми sensitive DSN, либо явно обозначены как templates.
* Production-wiring checklist документирован и включает Terraform DB/user и доставку env.
* Локальные тесты и `docker compose config` проходят.

## Связанные pull request и материалы

- [fix(deploy): validate production env before shutdown (LOS-137)](https://github.com/DafeCpp/product_dev_course/pull/238)

## Связанные задачи / продолжение

- LOS-109 — prod: добавить Redis и явный runtime env contract
- LOS-112 — ci: добавить проверку dev/prod compose drift и prod-wiring checklist

