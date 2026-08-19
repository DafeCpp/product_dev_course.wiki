# LOS-193 — BUG: смена пароля полностью сломана — POST /auth/change-password не проксируется (404), пользователь застревает

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-193/bug-smena-parolya-polnostyu-slomana-post-authchange-password-ne).

## Сведения

- Статус: завершена
- Завершена: 2026-07-16
- Метки: Platform Infra: разобранные инциденты, Bug

## Описание

## Проблема

`POST /auth/change-password` через auth-proxy возвращает **404 Not Found**. Любой пользователь, которому требуется сменить пароль (после admin-reset, при первом входе и т.п.), **не может завершить смену** и физически застревает на `/change-password` — все остальные роуты гейтятся `ProtectedRoute` по `password_change_required`, обхода нет.

Воспроизведено вручную (<issue id="72ceeb57-c376-446e-92ac-ae18bf8d87ea" href="https://linear.app/lostpointer/issue/LOS-182/teste2e-rasshirit-playwright-pokrytie-portal-i-obnovit-docsmanual">LOS-182</issue>, 2026-07-16):

1. Admin выполнил сброс пароля пользователю `qa_editor` (временный пароль, `password_change_required=true`).
2. `qa_editor` вошёл во временным паролем → корректно редиректнут на `/change-password`.
3. Заполнил форму (текущий/новый/подтверждение), нажал «Сменить пароль» → тост **«Ошибка запроса», HTTP 404,** `POST http://localhost:8080/auth/change-password`.
4. Пользователь остаётся на `/change-password` без возможности продолжить работу.

## Root cause

`/auth/change-password` **зарегистрирован на auth-service** (`auth_service/api/routes/auth.py:469`):

```python
app.router.add_post("/auth/change-password", change_password)
```

Но в auth-proxy для него **нет маршрута** — ни явного, ни через декларативную таблицу:

* `projects/frontend/apps/auth-proxy/src/routes/auth.ts` регистрирует только `/auth/login`, `/auth/register`, `/auth/refresh`, `/auth/logout`, `/auth/password-reset/request`, `/auth/password-reset/confirm`, `/auth/me` — `change-password` **среди них нет**.
* Декларативная таблица `projects/frontend/apps/auth-proxy/src/proxy/routes.ts` (ADR-09-подобный механизм) проксирует только `/auth/admin` (auth-admin) и набор `/api/v1/*` префиксов на auth-service — общего catch-all `/auth/*` тоже нет.

В итоге запрос физически некуда маршрутизировать — 404 на уровне самого auth-proxy (Fastify), до auth-service запрос не доходит.

## Влияние

Критично: весь флоу «смена пароля» (обязательный шаг после admin-reset, а также опциональная смена по желанию пользователя) **нерабочий end-to-end**. Пользователь после admin-reset получает валидный временный пароль, входит, но не может завершить onboarding и работать с порталом — тупик без workaround через UI.

## Как воспроизвести

1. `make dev-up`, войти `admin`/`Admin123`.
2. `/admin/users` → «Пароль↺» для любого пользователя (или создать нового и сбросить ему пароль).
3. Выйти, войти этим пользователем с временным паролем → редирект на `/change-password`.
4. Заполнить форму, отправить → `404` в консоли/network, пароль не меняется, пользователь застревает.

## Предложение

Добавить `change-password` в auth-proxy — либо явный хендлер в `routes/auth.ts` (по аналогии с `password-reset/confirm`, тоже требует передачи `Authorization`/cookie-контекста аутентифицированного пользователя), либо запись в декларативной таблице `routes.ts` (`auth-api`, prefix `/auth/change-password` → upstream auth-service). Учесть, что смена пароля также должна ротировать refresh/access-токены аналогично `change_password` в `auth_service/services/...` (сервис возвращает `new_tokens`, см. `auth.py:226` — проверить, что auth-proxy проставляет новые cookie так же, как в `/auth/login`/`/auth/refresh`).

Найдено при ручном прогоне <issue id="72ceeb57-c376-446e-92ac-ae18bf8d87ea" href="https://linear.app/lostpointer/issue/LOS-182/teste2e-rasshirit-playwright-pokrytie-portal-i-obnovit-docsmanual">LOS-182</issue> (сценарий TC-AUTH-07, `auth-flow.md`).

## Связанные pull request и материалы

- [fix(auth-proxy): proxy password changes (LOS-193)](https://github.com/DafeCpp/product_dev_course/pull/268)

## Связанные задачи / продолжение

- LOS-183 — release: выкатка Portal после завершения Playwright-тестирования

