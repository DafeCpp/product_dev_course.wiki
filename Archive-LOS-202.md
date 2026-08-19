# LOS-202 — frontend-common: довести branch coverage до 90%

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-202/frontend-common-dovesti-branch-coverage-do-90percent).

## Сведения

- Статус: завершена
- Завершена: 2026-07-18
- Метки: Test coverage: baseline, Improvement

## Описание

## Цель

Сохранить текущие ~94% lines и поднять branches с ~83% до ≥90%.

## Приоритетные области

* telemetry stream/query hooks;
* reconnect, abort, stale response и invalid payload;
* API helpers и error normalization;
* permission/shared UI helpers;
* cleanup subscriptions и boundary inputs.

## Требования к тестам

* Hooks тестировать с QueryClientProvider и контролируемыми fake timers/streams.
* Не добавлять snapshot-only тесты.

## Общие критерии готовности

* Свежий CI report показывает **≥90% lines и ≥90% branches**.
* Порог в Vitest/Jest поднят до достигнутого значения и не ниже 90%.
* Statements/functions не регрессируют относительно baseline.
* Покрыты loading, error, empty, success и forbidden states, где применимо.
* Тесты проверяют поведение через RTL/Jest, а не детали реализации.
* Полный test:coverage, type-check и build проходят.

## Связанные pull request и материалы

- [test(frontend-common): raise branch coverage to 90%](https://github.com/DafeCpp/product_dev_course/pull/279)

## Связанные задачи / продолжение

- LOS-209 — coverage: зафиксировать forced baseline и включить стартовые ratchet-пороги
- LOS-208 — frontend-common: подключить coverage baseline и CI artifacts

