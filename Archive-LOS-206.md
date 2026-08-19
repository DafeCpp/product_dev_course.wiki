# LOS-206 — backend-common: довести lines/branches coverage до 90%

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-206/backend-common-dovesti-linesbranches-coverage-do-90percent).

## Сведения

- Статус: завершена
- Завершена: 2026-07-18
- Метки: Test coverage: baseline, Improvement

## Описание

## Цель

Довести shared backend package до ≥90% lines и branches после стандартизации baseline в <issue id="0930a103-04b4-4014-afe0-40e33e55bacd" href="https://linear.app/lostpointer/issue/LOS-196/coverage-standartizirovat-baseline-otchyoty-i-ratchet-gejty">LOS-196</issue>.

## Приоритетные области

* migration discovery/checksum/sorting и error paths;
* config client и poller: reconnect, invalid payload, stale config;
* middleware/error handling/trace propagation;
* BaseRepository, DB pool и API parsers;
* worker и script runner lifecycle.

## Требования к тестам

* Использовать реальные временные файлы для migration tests вместо MagicMock Path.
* Покрыть success, invalid input, external failure, cancellation и cleanup.
* Не исключать shared infrastructure из измерения.

## Общие критерии готовности

* Свежий CI report показывает **≥90% lines и ≥90% branches**.
* Порог в CI поднят до достигнутого значения и не ниже 90%.
* Unit-тесты проверяют поведение и негативные ветви.
* Integration-тесты используют реальный PostgreSQL/TimescaleDB; БД не мокируется.
* Полный pytest, mypy/ruff и существующие integration-тесты проходят.
* Routes, services и repositories не исключены из coverage.

## Связанные pull request и материалы

- [test(backend-common): expand coverage scenarios (LOS-206)](https://github.com/DafeCpp/product_dev_course/pull/280)

## Связанные задачи / продолжение

- LOS-209 — coverage: зафиксировать forced baseline и включить стартовые ratchet-пороги
- LOS-120 — backend-common: тесты не гоняются ни в CI, ни в make test-backend — 14 падающих тестов в test_migrations.py
- LOS-207 — backend-common: стабилизировать полный pytest-набор перед coverage baseline

