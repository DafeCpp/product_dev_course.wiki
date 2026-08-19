# LOS-207 — backend-common: стабилизировать полный pytest-набор перед coverage baseline

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-207/backend-common-stabilizirovat-polnyj-pytest-nabor-pered-coverage).

## Сведения

- Статус: завершена
- Завершена: 2026-07-18
- Метки: Test coverage: baseline, Improvement

## Описание

## Цель

Сделать полный набор `projects/backend/common/tests/` зелёным, чтобы coverage baseline в <issue id="0930a103-04b4-4014-afe0-40e33e55bacd" href="https://linear.app/lostpointer/issue/LOS-196/coverage-standartizirovat-baseline-otchyoty-i-ratchet-gejty">LOS-196</issue> был валидным.

## Контекст

Локальный запуск после восстановления CI-job выявил 41 падение из 289 тестов. <issue id="f1eccbbc-39bb-42ca-818c-4edfdf2f3f3d" href="https://linear.app/lostpointer/issue/LOS-120/backend-common-testy-ne-gonyayutsya-ni-v-ci-ni-v-make-test-backend-14">LOS-120</issue> закрыла исходную проблему с незапускаемыми migration-тестами, но текущие регрессии шире: aiohttp response/assertions, mocks asyncpg, migrations, trace middleware и worker lifecycle.

## Что сделать

* Классифицировать падения: устаревшие тестовые ожидания либо дефекты production-кода.
* Исправить тесты по реальному публичному поведению; для migration-сценариев использовать `tmp_path` и реальные SQL-файлы.
* Исправить production-код только там, где тесты выявляют фактическое нарушение контракта.
* Прогнать полный `poetry run pytest`, mypy и ruff для backend-common.

## Готово, когда

* Полный pytest-набор backend-common зелёный.
* Не отключены и не исключены тесты/production-модули ради coverage.
* Измерение coverage в <issue id="0930a103-04b4-4014-afe0-40e33e55bacd" href="https://linear.app/lostpointer/issue/LOS-196/coverage-standartizirovat-baseline-otchyoty-i-ratchet-gejty">LOS-196</issue> может завершаться с отчётами и без test failures.

## Связанные pull request и материалы

- [fix(backend-common): stabilize quality checks](https://github.com/DafeCpp/product_dev_course/pull/274)

## Связанные задачи / продолжение

- LOS-206 — backend-common: довести lines/branches coverage до 90%
- LOS-120 — backend-common: тесты не гоняются ни в CI, ни в make test-backend — 14 падающих тестов в test_migrations.py

