# LOS-77 — deploy: docker system prune --volumes удаляет данные Grafana/Loki при релизе

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-77/deploy-docker-system-prune-volumes-udalyaet-dannye-grafanaloki-pri).

## Сведения

- Статус: завершена
- Завершена: 2026-07-12
- Метки: Platform Infra: разобранные инциденты

## Описание

В `.github/workflows/deploy.yml` (шаг «Deploy via SSH») выполняется `docker system prune -af --volumes` в момент, когда весь стек уже остановлен через `docker compose down`. Volumes `experiment-loki-data` и `experiment-grafana-data` в этот момент «не используются» — на старых версиях Docker prune удалит их вместе с историей логов и дашбордами. Это происходит при каждом релизе.

**Что сделать:**

* Заменить на `docker image prune -af` + `docker builder prune -f` (без `--volumes`).
* Проверить, что после релиза volumes `experiment-loki-data` / `experiment-grafana-data` сохраняются.

Однострочный фикс, риск потери данных реальный.

## Связанные pull request и материалы

- [Fix deploy cleanup to preserve Grafana and Loki volumes](https://github.com/DafeCpp/product_dev_course/pull/230)

## Связанные задачи / продолжение

- LOS-132 — Инцидент v1.3.1: config-service доехал в прод без Terraform-БД и без env — деплой уронил прод

