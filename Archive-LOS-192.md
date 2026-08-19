# LOS-192 — BUG: stale active_project_id в localStorage переживает logout — спурьезные 403 у следующего пользователя

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-192/bug-stale-active-project-id-v-localstorage-perezhivaet-logout).

## Сведения

- Статус: завершена
- Завершена: 2026-07-16
- Проект Linear: Experiment Portal
- Метки: Bug

## Описание

## Проблема

При смене пользователя в одном браузере (logout admin → login другим юзером без доступа к тому же проекту) на страницах, использующих `getActiveProjectId()` (напр. `/webhooks`), при первой загрузке улетают запросы со **старым** `project_id` от предыдущего пользователя → `403 Forbidden` + error-тосты, хотя корректное пустое состояние («У вас нет проектов») в итоге отображается верно.

Воспроизведено вручную (<issue id="72ceeb57-c376-446e-92ac-ae18bf8d87ea" href="https://linear.app/lostpointer/issue/LOS-182/teste2e-rasshirit-playwright-pokrytie-portal-i-obnovit-docsmanual">LOS-182</issue>, 2026-07-16): `admin` работал в проекте `9058eca8…`; вышел, зарегистрировал и вошёл вторым пользователем `qa_viewer` (без единого проекта). При открытии `/webhooks`:

```
GET /api/v1/webhooks?project_id=9058eca8-987f-440b-8ae2-edb229035c1a&page_size=100 => 403
GET /api/v1/webhooks/deliveries?project_id=9058eca8-...&page=1&page_size=20 => 403
```

UI при этом корректно показывает «У вас нет проектов», но перед этим успевают уйти 2 забракованных запроса с 403 в консоли и всплывающими тостами ошибок.

## Root cause

`utils/activeProject.ts` хранит выбранный проект в **глобальном** (не per-user) ключе `localStorage['experiment_portal.active_project_id']`.

`pages/Webhooks.tsx:27`:

```ts
const [projectId, setProjectId] = useState(() => getActiveProjectId() ?? '')
```

— состояние инициализируется **синхронно** значением из localStorage ещё до того, как загрузится список проектов текущего пользователя.

`pages/Webhooks.tsx:77,133`:

```ts
enabled: !!projectId,
```

— раз `projectId` truthy сразу при монтировании (из старого значения), запросы webhooks/deliveries улетают немедленно с чужим/устаревшим `project_id`.

Только после резолва `projectsData` срабатывает корректирующий `useEffect` (строки 36-55), который очищает `projectId`/`activeProjectId`, если у пользователя 0 проектов или сохранённый ID больше не существует в его списке — но к этому моменту ошибочные запросы уже ушли.

Ключевой недостающий шаг: `Layout.tsx` logout-хендлер делает только `queryClient.clear()` (`onSuccess` в `logoutMutation`), но **не вызывает** `setActiveProjectId('')` — поэтому значение переживает logout и утекает в сессию следующего пользователя на этом браузере.

Тот же паттерн (`useState(() => getActiveProjectId() ?? '')` + запрос до валидации) используется и в других местах (`ExperimentsList.tsx`, `SensorsList.tsx`, `TelemetryViewer.tsx`, `CreateExperimentModal.tsx`) — потенциально подвержены той же гонке.

## Влияние

Не является обходом авторизации (backend корректно отдаёт 403, чужие данные не показываются) — это UX/шум-баг: спурьезные error-тосты и лишние 403 в консоли при смене пользователя на одном браузере (общий/kiosk-компьютер, ручное тестирование с несколькими ролями). Также минорная утечка: чужой `project_id` (opaque UUID) виден в localStorage браузера следующему пользователю.

## Предложение

Очищать `experiment_portal.active_project_id` (и любые другие per-workspace ключи) в logout-хендлере (`Layout.tsx`, `logoutMutation.onSuccess`) вместе с `queryClient.clear()`. Дополнительно можно защититься на уровне `activeProject.ts`, проверяя, что сохранённый `project_id` есть в списке проектов текущего пользователя, прежде чем инициализировать из него состояние (не полагаться только на постфактум-коррекцию через `useEffect`).

## Как воспроизвести

1. `make dev-up`, войти `admin`/`Admin123`, открыть любой проект (напр. `/experiments`) — `active_project_id` проставится в localStorage.
2. Выйти, зарегистрировать нового пользователя без доступа к проектам admin'а, войти им.
3. Открыть `/webhooks` (или `/sensors`, `/telemetry`, `/experiments`) — в консоли/network видны запросы со старым `project_id` → `403`, прежде чем UI покажет корректное пустое состояние.

Найдено при ручном прогоне <issue id="72ceeb57-c376-446e-92ac-ae18bf8d87ea" href="https://linear.app/lostpointer/issue/LOS-182/teste2e-rasshirit-playwright-pokrytie-portal-i-obnovit-docsmanual">LOS-182</issue>.

## Связанные pull request и материалы

- [fix(portal): clear workspace storage on logout (LOS-192)](https://github.com/DafeCpp/product_dev_course/pull/269)

## Связанные задачи / продолжение

- LOS-183 — release: выкатка Portal после завершения Playwright-тестирования

