# LOS-190 — BUG: audit-writes from experiment-service 404 — AUTH_SERVICE_URL env missing /api/v1 suffix

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-190/bug-audit-writes-from-experiment-service-404-auth-service-url-env).

## Сведения

- Статус: завершена
- Завершена: 2026-07-16
- Проект Linear: Bartini
- Метки: Bug

## Описание

## Проблема

Аудит-лог остаётся пустым для действий experiment-service (`experiment.create`, `run.create`, ...), несмотря на то что эндпоинт `GET /api/v1/audit-log` работает.

Воспроизведено вручную (<issue id="72ceeb57-c376-446e-92ac-ae18bf8d87ea" href="https://linear.app/lostpointer/issue/LOS-182/teste2e-rasshirit-playwright-pokrytie-portal-i-obnovit-docsmanual">LOS-182</issue>, прогон 2026-07-16): создал проект → эксперимент → run через Portal, все запросы `201`, но `/admin/audit` остался пустым (`Записей аудит-лога не найдено`).

## Root cause

`experiment_service/services/audit_client.py:20-23`:

```python
def __init__(self, auth_service_url: str, session: ClientSession) -> None:
    # Strip trailing slash; auth_service_url already includes /api/v1
    base = str(auth_service_url).rstrip("/")
    self._endpoint = f"{base}/internal/audit"
```

Клиент **ожидает**, что `AUTH_SERVICE_URL` уже включает суффикс `/api/v1`.

`docker-compose.yml:266` для experiment-service действительно задаёт дефолт с суффиксом:

```yaml
- AUTH_SERVICE_URL=${AUTH_SERVICE_URL:-http://auth-service:8001/api/v1}
```

Но верхнеуровневый `.env:52` уже определяет `AUTH_SERVICE_URL=http://auth-service:8001` (**без** `/api/v1`) — эта переменная подставляется вместо дефолта из compose, и experiment-service реально получает `http://auth-service:8001` (подтверждено через `docker compose exec experiment-service env`).

В итоге `audit_client` шлёт `POST http://auth-service:8001/internal/audit`, а маршрут в auth-service зарегистрирован как `/api/v1/internal/audit` (`auth_service/api/routes/audit.py:135`) → **404**.

Подтверждено логами experiment-service:

```
event='Audit write failed' status=404 action='experiment.create' response='404: Not Found' path='/api/v1/experiments'
event='Audit write failed' status=404 action='run.create' response='404: Not Found'
```

## Влияние

Все действия experiment-service (create/update/delete project, experiment, run, capture session, sensor и т.д.) **не попадают в аудит-лог**. Это тихий отказ (`warning`, не роняет основной запрос), поэтому легко пропустить — обнаружено только сквозным ручным прогоном через UI.

## Предложение

Либо:

1. Развести переменные окружения — отдельная `AUTH_SERVICE_INTERNAL_URL` (с `/api/v1`) для межсервисных вызовов, не завязанная на общий `.env` `AUTH_SERVICE_URL`; либо
2. `audit_client.py` не полагаться на то, что base включает `/api/v1` — собирать URL как `f"{base}/api/v1/internal/audit"` с нормализацией (аналогично другим межсервисным клиентам), либо
3. Убрать переопределение `AUTH_SERVICE_URL` в `.env` (без суффикса), если оно нужно только для сервисов, ожидающих суффикс от compose-дефолта.

Нужно также проверить, не задет ли этой же проблемой telemetry-ingest-service или другие потребители `AUTH_SERVICE_URL` (см. docker-compose.yml:308, 342, 374 — разные дефолты с/без `/api/v1`).

## Как воспроизвести

1. `make dev-up`
2. Войти в Portal (`admin`/`Admin123`), создать проект → эксперимент → run.
3. Открыть `/admin/audit` — записей нет.
4. `docker compose logs experiment-service | grep "Audit write failed"` — видно `status=404`.

Найдено при ручном прогоне <issue id="72ceeb57-c376-446e-92ac-ae18bf8d87ea" href="https://linear.app/lostpointer/issue/LOS-182/teste2e-rasshirit-playwright-pokrytie-portal-i-obnovit-docsmanual">LOS-182</issue>.

## Связанные pull request и материалы

- [fix(experiment): normalize audit auth URL (LOS-190)](https://github.com/DafeCpp/product_dev_course/pull/267)

## Связанные задачи / продолжение

- LOS-183 — release: выкатка Portal после завершения Playwright-тестирования
- LOS-195 — BUG: /admin/audit показывает пусто — фронтенд ждёт {entries,total,...}, API отдаёт голый массив

