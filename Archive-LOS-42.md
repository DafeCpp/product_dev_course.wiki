# LOS-42 — feat: config-service RFC-0001 — runtime platform configuration (Phase 1 + Phase 2)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-42/feat-config-service-rfc-0001-runtime-platform-configuration-phase-1).

## Сведения

- Статус: завершена
- Завершена: 2026-07-07
- Проект Linear: Bartini
- Метки: Feature

## Описание

## PR

<pull-request id="4b8c322f-afe4-4971-ba20-77f81f4414fa" href="https://linear.app/lostpointer/review/featconfig-service-implement-rfc-0001-config-service-phase-1-phase-2-78214c282146">DafeCpp/product_dev_course#57</pull-request>

## Что реализовано

Сервис `config-service` (порт 8005) по RFC-0001 — runtime-конфигурация платформы (feature flags, QoS, kill-switches), полностью доведён до прода.

**API:** CRUD, optimistic locking (`If-Match`), idempotency keys, dry-run, rollback, bulk-эндпоинт с ETag, RBAC (fine-grained permissions + встроенные роли viewer/editor/operator/admin, 4-eyes), редакция sensitive-значений, paranoid-read, compat-проверки JSON Schema.

**Роутинг:** явный префикс `/api/config-service/v1/*` в auth-proxy (ADR-09).

**Consumer SDK:** polling + ETag-кеш + fallback-файл + ENV-override; подключён в telemetry-ingest для динамических rate-limits.

**Frontend:** admin-UI `/admin/configs` в experiment-portal (CRUD, activate/rollback, history, RBAC-gated actions).

**Инфра:** docker-compose (dev) + prod deploy (deploy.yml matrix, docker-compose.prod.yml, one-shot migrate, Terraform config_db).

**Наблюдаемость:** Prometheus alerts, consumer-guide, OpenAPI 3.1 spec.

**Тесты:** unit + integration (RBAC-матрица, sensitive redaction, idempotency) + сквозной E2E через стек включая браузерную проверку UI (<issue id="507f7576-68b5-4b3b-878e-d8f2f2bb3d9d" href="https://linear.app/lostpointer/issue/LOS-58/teste2e-skvoznoe-testirovanie-config-service-cherez-stek-playwright">LOS-58</issue>).

## Дочерние задачи (все Done)

<issue id="bc3b0087-9498-4ee7-aa5f-a271e99fc57c" href="https://linear.app/lostpointer/issue/LOS-47/config-service-rebase-vetki-na-develop-zelyonaya-baza">LOS-47</issue>, <issue id="d12990b4-a81d-46da-8ea7-1479fa5f08f3" href="https://linear.app/lostpointer/issue/LOS-48/config-service-routing-v-auth-proxy-po-adr-09">LOS-48</issue>, <issue id="5587ca62-afc8-4bd1-ad48-89d9ece0c457" href="https://linear.app/lostpointer/issue/LOS-49/config-service-openapi-31-spec">LOS-49</issue>, <issue id="517b8293-592f-4585-bd8d-b339fc0d1b1c" href="https://linear.app/lostpointer/issue/LOS-50/config-service-consumer-sdk-pollingetag-keshfallback-fajlenv-override">LOS-50</issue>, <issue id="6ebe6d3a-3f48-4716-a913-b7ac93525813" href="https://linear.app/lostpointer/issue/LOS-51/config-service-phase-3-doki-potrebitelej-alerty-grafana-security-audit">LOS-51</issue>, <issue id="e156bef6-4a03-43ee-898d-731cb931f712" href="https://linear.app/lostpointer/issue/LOS-53/config-service-dobavit-v-docker-compose-servis-migraciya-healthcheck">LOS-53</issue>, <issue id="f45b9abf-359a-4a95-870e-d05fd75c9c7a" href="https://linear.app/lostpointer/issue/LOS-55/config-service-rbac-roli-viewer-editor-operator-admin">LOS-55</issue>, <issue id="e8d5656b-9077-4f2a-b50b-acaeca7df3bb" href="https://linear.app/lostpointer/issue/LOS-57/featfrontend-ui-upravleniya-konfigami-config-service">LOS-57</issue>, <issue id="507f7576-68b5-4b3b-878e-d8f2f2bb3d9d" href="https://linear.app/lostpointer/issue/LOS-58/teste2e-skvoznoe-testirovanie-config-service-cherez-stek-playwright">LOS-58</issue>, <issue id="7a93ce86-6b8c-4f6e-bf0e-690aee4d016f" href="https://linear.app/lostpointer/issue/LOS-59/fixdeploy-config-service-ne-zavedyon-v-prod-deploj-migraciirbac-ne">LOS-59</issue>.

## Вне эпика

<issue id="601e4184-5ee3-452f-a772-f30ea6a878f3" href="https://linear.app/lostpointer/issue/LOS-56/feat-qos-konfigi-dlya-endpointov-backend-servisov-cherez-config">LOS-56</issue> (QoS-конфиги для эндпоинтов backend-сервисов) вынесена отдельной задачей — это следующий этап, не Phase 1-3 RFC-0001.

## Связанные задачи / продолжение

- LOS-46 — ADR-09: принять схему явных префиксов /api/{service}/v1 в auth-proxy

