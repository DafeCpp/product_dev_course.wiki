# LOS-252 — ws_telem съедает 85-88% ядра при clients=0 — JSON строится до проверки клиентов

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-252/ws-telem-suedaet-85-88percent-yadra-pri-clients0-json-stroitsya-do).

## Сведения

- Статус: завершена
- Завершена: 2026-08-17

## Описание

## Симптом

Диагностика LOS-219/250 (RC_PROFILE_LOOP + LogCoreLoad(), PR #297) на реальном железе показала:

```
CORE TASKS: vehicle_ctrl=92.9% ws_telem=87.9% IDLE1=6.6% IDLE0=7.3% main=1.6% tcpip=0.2%
            sys_evt=0.0% ipc0=0.1% Tmr Svc=0.0% dns_srv=0.0% httpd=0.0% ipc1=0.2%
            esp_timer=0.4% wifi=2.6% udp_send=0.0% udp_ctrl=0.0%
CORE LOAD: core0_busy=92.7% core1_busy=93.4%
```

`ws_telem_channel: 196 frames sent in 10s, clients=0` — **ни одного подключённого WS-клиента**, но задача `ws_telem` занимает **85-88% целого ядра**. Оба ядра ESP32-S3 практически насыщены: core 1 — ожидаемо (`vehicle_ctrl`, control loop), но core 0 занят почти целиком именно `ws_telem`, а не WiFi/httpd/tcpip (те — единицы процентов или 0%).

## Причина

`projects/firmware_common/esp32/include/firmware_common/esp32/ws_telem_channel.hpp`, `WsTelemChannel::Run()`:

```cpp
for (;;) {
  if (xQueueReceive(queue_, &snap_, portMAX_DELAY) != pdTRUE) continue;
  std::string json = build_(snap_);       // <-- ВСЕГДА строит JSON
  WebSocketSendTelem(json.c_str());       // <-- а тут короткое замыкание при clients=0
  ...
}
```

`build_` — это `BuildTelemJson()` (`projects/rc_vehicle/firmware/common/control_components.cpp:321`): дерево cJSON примерно на 50-80 полей (imu/calib/mag/...), каждое `cJSON_AddNumberToObject` — отдельная аллокация на куче + позже `cJSON_PrintUnformatted` форматирует каждое число через `sprintf`-подобный путь (double→string) — по комментарию в файле уже отмечено как "крайне прожорливо по стеку на xtensa newlib".

`WebSocketSendTelem()` (`projects/firmware_common/esp32/src/websocket_server.cpp:120`) действительно дёшево обрывается, если `httpd_get_client_list()` вернул 0 клиентов — но JSON к этому моменту уже построен. При ~20 кадрах/сек (`RC_TELEM_SEND_INTERVAL_MS`=50мс) и ~85-88% загрузки ядра — это **\~40+ мс CPU на кадр**, потраченные на JSON, который никто не получает.

## Почему не тривиально просто пропустить построение

`WebSocketGetClientCount()` — кешированное значение (atomic), обновляется **только внутри** `WebSocketSendTelem()`. Если в `Run()` просто пропускать `build_()`+`WebSocketSendTelem()` при `WebSocketGetClientCount() == 0`, кеш заморозится на 0 навсегда и обновляться будет нечему — после подключения нового клиента телеметрия никогда не возобновится (сама функция, которая могла бы обновить кеш, перестанет вызываться).

## Предлагаемый фикс

Вынести лёгкий, дешёвый запрос числа клиентов (`httpd_get_client_list()` без построения/отправки JSON) в отдельную функцию, например `WebSocketRefreshAndGetClientCount()`, и вызывать её в начале `Run()` **до** `build_(snap_)`:

```cpp
for (;;) {
  if (xQueueReceive(queue_, &snap_, portMAX_DELAY) != pdTRUE) continue;
  if (WebSocketRefreshAndGetClientCount() == 0) {
    continue;  // кеш обновлён, дорогой build_()/send пропущены
  }
  std::string json = build_(snap_);
  WebSocketSendTelem(json.c_str());
  ...
}
```

`httpd_get_client_list()` сам по себе дешёвый (просто читает внутреннюю таблицу сессий httpd, без I/O на клиента) — двойной вызов (в проверке + внутри `WebSocketSendTelem()`, если клиенты всё же есть) не проблема; экономия именно на пропуске построения JSON.

## Не для PR #297

Отдельный баг от профайлера LOS-219 (найден благодаря его диагностике, но требует функционального фикса, а не только измерений) — отдельный тикет/PR по конвенции проекта.

## Связано

* LOS-219 / LOS-250 — диагностика control loop (RC_PROFILE_LOOP), PR #297, откуда обнаружена находка.

## Связанные pull request и материалы

- [perf(firmware): закрепить ws_telem/httpd/diag_log за core0 (LOS-252)](https://github.com/DafeCpp/product_dev_course/pull/315)
- [perf(firmware): вынести PrintDiagnostics() с control-loop таска (LOS-252)](https://github.com/DafeCpp/product_dev_course/pull/314)
- [perf(firmware): заменить cJSON на JsonWriter в телеметрическом кадре (LOS-252)](https://github.com/DafeCpp/product_dev_course/pull/313)
- [perf(firmware): не строить телеметрический JSON при нуле WS-клиентов (LOS-252)](https://github.com/DafeCpp/product_dev_course/pull/312)

## Связанные задачи / продолжение

- LOS-39 — FW-R18: drive_mode + stab_enabled marks in downloadable telemetry log
- LOS-213 — Тестовый запуск машинки
- LOS-282 — Протобуф/схема для TelemetryLogFrame вместо ручной побайтовой (де)сериализации
- LOS-250 — Прогон RC_PROFILE_LOOP: найти, почему цикл идёт ~270 Гц вместо 500

