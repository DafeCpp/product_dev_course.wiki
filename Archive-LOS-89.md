# LOS-89 — backend-common: единая реализация Idempotency-Key (сейчас две независимые)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-89/backend-common-edinaya-realizaciya-idempotency-key-sejchas-dve).

## Сведения

- Статус: завершена
- Завершена: 2026-07-13
- Метки: Platform Infra: разобранные инциденты

## Описание

Idempotency-Key реализован дважды и независимо:

* **experiment-service:** `repositories/idempotency.py` (137 строк) + `services/idempotency.py` (117 строк)
* **config-service:** `repositories/idempotency_repo.py` (74 строки) + `services/idempotency.py` (87 строк)

Один и тот же контракт (заголовок `Idempotency-Key`, кэш ответа, конфликт при повторе с другим телом), две реализации с разными деталями — поведение сервисов может расходиться.

**Что сделать:**

* Сравнить обе реализации, выбрать целевую семантику (включая формат таблицы и обработку конфликтов — в config-service есть метрика `config_idempotency_hits_total`, учесть).
* Вынести в `backend_common`: репозиторий + сервис (или middleware) + шаблон SQL-миграции таблицы `idempotency_keys`.
* Перевести оба сервиса, покрыть общими тестами в `common/tests`.

## Связанные pull request и материалы

- [Unify backend Idempotency-Key implementation](https://github.com/DafeCpp/product_dev_course/pull/231)

## Связанные задачи / продолжение

- LOS-127 — config-service: гонка при создании конфига с одинаковым Idempotency-Key

