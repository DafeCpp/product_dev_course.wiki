# LOS-161 — docs: очистить старую документацию от списков задач и перенести актуальные задачи в Linear

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-161/docs-ochistit-staruyu-dokumentaciyu-ot-spiskov-zadach-i-perenesti).

## Сведения

- Статус: завершена
- Завершена: 2026-07-15

## Описание

## Цель

Провести аудит старой документации с локальными списками задач и оставить Linear единственным источником актуальных задач.

## Что сделать

* Найти в репозитории Markdown-документы, README и другие материалы со старыми списками задач, backlog'ами и планами работ.
* Для каждого пункта определить, является ли он актуальным, уже выполненным или устаревшим.
* Актуальные задачи, которых ещё нет в Linear, перенести в отдельные Linear issues с контекстом, приоритетом и зависимостями.
* Для уже существующих задач добавить ссылки на соответствующие Linear issues вместо дублирования описаний.
* Удалить либо сократить устаревшие и дублирующие списки задач в репозитории.
* Сохранить полезную навигацию и ссылки на Linear там, где документация нужна как индекс.

## Критерии готовности

* Проведён инвентарный список найденных источников и принятых решений по каждому.
* Все актуальные задачи представлены в Linear или явно отмечены как уже существующие.
* В репозитории не осталось активных локальных backlog'ов, дублирующих Linear.
* Изменения документации оформлены отдельным PR со ссылкой на эту задачу.
* В описании PR указаны перенесённые задачи и удалённые/обновлённые файлы.

## Связанные pull request и материалы

- [docs: remove obsolete RC vehicle technical specification (LOS-161)](https://github.com/DafeCpp/product_dev_course/pull/251)
- [docs: replace archived task links with Linear references (LOS-161)](https://github.com/DafeCpp/product_dev_course/pull/248)

## Связанные задачи / продолжение

- LOS-66 — [EPIC] RFC-0004: Experiment control — discovery, прототипы, RFC-0004a/b
- LOS-138 — RFC: Вычисляемые/производные величины (computed channels)
- LOS-139 — RFC: Алерты по значениям датчиков
- LOS-151 — auth: SMTP integration for password reset
- LOS-156 — [EPIC] Mobile client — Android app
- LOS-141 — backend(script-*): implement git_client.py (shared module)
- LOS-12 — Firmware: Kids Mode Phase 3 — NVS storage for kids_mode config
- LOS-11 — Firmware: Kids Mode Phase 2 — WebSocket API for kids_mode config
- LOS-15 — Firmware: Auto-calibration via manual throttle (operator drives, firmware collects IMU data)
- LOS-158 — Интеграция LSM6DS3 (6-DOF IMU)
- LOS-142 — [EPIC] Phase 6: Frontend RBAC + Scripts (Permissions, Audit, Scripts UI)
- LOS-160 — Интеграция магнитометра MMC5983
- LOS-159 — Интеграция ICM-20948 (9-DOF IMU)
- LOS-140 — docs(tasks.md): migrate RFC drafts to Linear (LOS-138, LOS-139)
- LOS-177 — frontend: заменить prompt и унифицировать форматирование дат
- LOS-176 — frontend: оптимизировать рендеринг таблиц, telemetry и длинных списков
- LOS-175 — frontend: добавить Error Boundary и безопасные guards для route params
- LOS-174 — frontend: accessibility pass для Experiment Portal
- LOS-173 — frontend: показывать ошибки авторизации в production и унифицировать error UI
- LOS-172 — frontend: завершить миграцию Experiment Portal на MD3 tokens
- LOS-171 — RC vehicle: приёмочные испытания Kids Mode на железе
- LOS-170 — RC vehicle: пересмотреть унификацию firmware API для MCU-платформ
- LOS-169 — RC vehicle: откалибровать малый throttle и dead zone ESC в тестовых режимах
- LOS-168 — RC vehicle: исправить торможение при движении назад
- LOS-167 — RC vehicle: мобильное приложение управления и телеметрии
- LOS-166 — [EPIC] Firmware core: упростить архитектуру ядра и стабилизации без изменения поведения
- LOS-165 — RC vehicle: spike optical-flow одометрии с PMW3901 и ToF
- LOS-163 — RC vehicle: телеметрия в платформу и синхронизация времени
- LOS-162 — RC vehicle: hardware bring-up и интеграция RC/Wi‑Fi управления

