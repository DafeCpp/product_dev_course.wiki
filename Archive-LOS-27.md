# LOS-27 — FW-CI4: CI coverage report for firmware host tests (lcov + HTML artifact)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-27/fw-ci4-ci-coverage-report-for-firmware-host-tests-lcov-html-artifact).

## Сведения

- Статус: завершена
- Завершена: 2026-08-17
- Проект Linear: RC car
- Метки: Improvement

## Описание

## Описание

Host-тесты прошивки (~800+ GTest) гоняются в CI, но покрытие не измеряется. Инфраструктура уже есть: `tests/CMakeLists.txt` содержит опцию `ENABLE_COVERAGE` и цель `coverage` (lcov + genhtml).

## Задачи

- [ ] Job/шаг `coverage` в workflow: `apt-get install lcov`, cmake с `-DENABLE_COVERAGE=ON -DCMAKE_BUILD_TYPE=Debug`, цель `coverage`
- [ ] Публикация HTML-отчёта через `upload-artifact@v4` + summary (`lcov --summary`) в лог job
- [ ] (Опц.) Порог покрытия (`lcov --fail-under-lines N`) — после замера базового уровня

## Критерии приёмки

* В CI на PR с изменениями `projects/rc_vehicle/firmware/**` считается покрытие, HTML-отчёт доступен артефактом, % виден в логе.

**Файлы:** `.github/workflows/firmware-tests.yml`, `projects/rc_vehicle/firmware/tests/CMakeLists.txt`
