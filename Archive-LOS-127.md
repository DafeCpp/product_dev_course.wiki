# LOS-127 — config-service: гонка при создании конфига с одинаковым Idempotency-Key

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-127/config-service-gonka-pri-sozdanii-konfiga-s-odinakovym-idempotency-key).

## Сведения

- Статус: завершена
- Завершена: 2026-08-17
- Проект Linear: Bartini
- Метки: Bug

## Описание

`configs.py:158` — путь только проверяет закэшированный ответ, затем выполняет create, и только потом сохраняет ключ идемпотентности.

При двух параллельных POST с одинаковым `Idempotency-Key` оба запроса могут увидеть "miss" и выполнить мутацию до того, как любой из них сохранит ответ → второй запрос может создать дублирующий побочный эффект или упасть на unique-constraint конфига вместо replay первого 201.

## Что сделать

Вставлять pending-резервацию перед `svc.create`, как это уже сделано в идемпотентности experiment-service.

## Связано

<issue id="aba28f8c-ac0a-41a2-896a-0aaefa4bffb8" href="https://linear.app/lostpointer/issue/LOS-89/backend-common-edinaya-realizaciya-idempotency-key-sejchas-dve">LOS-89</issue> (унификация двух независимых реализаций Idempotency-Key в config-service и experiment-service) — эта гонка, возможно, закроется как часть той унификации, а не отдельным патчем.

## Источник

[https://github.com/DafeCpp/product_dev_course/pull/228#discussion_r3566586219](<https://github.com/DafeCpp/product_dev_course/pull/228#discussion_r3566586219>)

## Связанные задачи / продолжение

- LOS-89 — backend-common: единая реализация Idempotency-Key (сейчас две независимые)

