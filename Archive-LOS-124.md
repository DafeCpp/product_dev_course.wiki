# LOS-124 — auth-proxy: CORS не разрешает If-Match/Idempotency-Key для мутаций config-service

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-124/auth-proxy-cors-ne-razreshaet-if-matchidempotency-key-dlya-mutacij).

## Сведения

- Статус: завершена
- Завершена: 2026-07-15
- Проект Linear: Bartini
- Метки: Bug

## Описание

`experiment-portal/src/api/configs.ts:67` — новые мутации конфигов шлют заголовок `If-Match` (create — ещё и `Idempotency-Key`), но CORS allowlist auth-proxy их не включает.

При дефолтном кросс-origin dev-стенде (`localhost:3000` → `localhost:8080`) браузерный preflight для PATCH/DELETE/activate-запросов отклоняется до того, как запрос дойдёт до прокси.

Добавить эти заголовки config-service в `allowedHeaders` CORS-конфигурации auth-proxy.

## Источник

[https://github.com/DafeCpp/product_dev_course/pull/228#discussion_r3566586213](<https://github.com/DafeCpp/product_dev_course/pull/228#discussion_r3566586213>)

## Связанные pull request и материалы

- [LOS-124: allow config mutation CORS headers](https://github.com/DafeCpp/product_dev_course/pull/246)

