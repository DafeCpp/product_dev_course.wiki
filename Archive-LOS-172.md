# LOS-172 — frontend: завершить миграцию Experiment Portal на MD3 tokens

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-172/frontend-zavershit-migraciyu-experiment-portal-na-md3-tokens).

## Сведения

- Статус: завершена
- Завершена: 2026-08-02
- Проект Linear: Experiment Portal

## Описание

Завершить незавершённую миграцию цветов Experiment Portal на Material Design 3.

Проверка текущего кода показывает, что в component/page SCSS всё ещё остаются hardcoded rgba старой teal/amber палитры.

Что сделать:

* заменить hardcoded цвета на CSS/SCSS tokens из colors.scss;
* убрать !important из FloatingActionButton.scss;
* устранить дублирование .btn-sm;
* упростить глубокие селекторы Layout.scss;
* удалить неиспользуемый .experiment-detail__hero;
* прогнать визуальную проверку основных страниц и контрастов.

Источник: docs/frontend-review.md, разделы 1–2.

## Связанные pull request и материалы

- [LOS-172: adopt shared web styles and tokens](https://github.com/DafeCpp/product_dev_course/pull/319)

## Связанные задачи / продолжение

- LOS-161 — docs: очистить старую документацию от списков задач и перенести актуальные задачи в Linear
- LOS-281 — [EPIC] Общая web-платформа и дизайн-система для task_tracker и product_dev_course

