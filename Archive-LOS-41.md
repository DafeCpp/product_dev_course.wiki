# LOS-41 — RFC-0004: Experiment control architecture exploration (docs workspace)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-41/rfc-0004-experiment-control-architecture-exploration-docs-workspace).

## Сведения

- Статус: завершена
- Завершена: 2026-07-09
- Метки: Research

## Описание

## PR

[DafeCpp/product_dev_course#61](<https://linear.app/lostpointer/review/docsexperiment-control-exploration-workspace-for-rfc-0004-aa0e38838c0a>)

## Что сделано

Рабочее пространство `docs/experiment-control/` с разведочными заметками перед оформлением RFC-0004:

* `README.md` — контекст (прецедент RC Vehicle, связь с RFC-0002/0003), навигация
* `design-notes.md` — latency-бюджет по частотам управления, 5 вариантов архитектуры (edge control, hybrid, Python service, RT-backend, industrial protocol), детальный разбор рекомендуемого **Control Gateway** паттерна (SCADA split), разбиение на RFC-0004a/0004b, open questions
* `options-comparison.md` — сводная таблица вариантов по NFR (частота, задержка, отказоустойчивость, стоимость, масштабируемость)
* `customer-questions.md` — вопросы к заказчику для discovery

**Статус:** PR открыт, ожидает review/merge. Merge закроет эту задачу («Closes <issue id="451e613d-4613-4133-ae30-a0f9f2e64ca4" href="https://linear.app/lostpointer/issue/LOS-41/rfc-0004-experiment-control-architecture-exploration-docs-workspace">LOS-41</issue>» в PR).

## Следующий шаг

Дальнейшая работа декомпозирована в эпик <issue id="439ab1bd-b8df-41d5-b628-607d23ea6f44" href="https://linear.app/lostpointer/issue/LOS-66/epic-rfc-0004-experiment-control-discovery-prototipy-rfc-0004ab">LOS-66</issue> «[EPIC] RFC-0004: Experiment control — discovery, прототипы, RFC-0004a/b» (9 задач по §12 «Следующие шаги» design-notes: discovery ④/⑤ + use cases, safety review, два прототипа, спецификация протокола, RFC-0004a/b).

## Связанные pull request и материалы

- [docs(experiment-control): exploration workspace for RFC-0004](https://github.com/DafeCpp/product_dev_course/pull/214)
- [docs(experiment-control): exploration workspace for RFC-0004](https://github.com/DafeCpp/product_dev_course/pull/61)

## Связанные задачи / продолжение

- LOS-66 — [EPIC] RFC-0004: Experiment control — discovery, прототипы, RFC-0004a/b

