# LOS-179 — Отключить CodeQL-тесты в CI

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-179/otklyuchit-codeql-testy-v-ci).

## Сведения

- Статус: завершена
- Завершена: 2026-07-15
- Метки: Platform Infra: разобранные инциденты

## Описание

## Цель

Отключить запуск CodeQL-тестов/анализа в CI.

## Что сделать

* Найти все workflow и job'ы GitHub Actions, связанные с CodeQL.
* Отключить их запуск, не затрагивая остальные CI-проверки.
* Удалить или обновить связанные обязательные проверки/условия branch protection, если они больше не должны блокировать merge.
* Обновить документацию CI, если в ней упоминается обязательный CodeQL-анализ.

## Критерии готовности

* CodeQL job'ы не запускаются в обычных CI workflow.
* Остальные тесты, линтеры и сборки продолжают выполняться.
* Pull request не блокируется отсутствующим CodeQL check.
* Изменения проверены на валидность YAML/workflow-конфигурации.

## Связанные pull request и материалы

- [ci: remove obsolete CodeQL cleanup](https://github.com/DafeCpp/product_dev_course/pull/252)

