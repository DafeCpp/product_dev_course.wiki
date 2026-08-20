# LOS-18 — Firmware: Binary HTTP endpoint GET /api/log.bin for fast telemetry download

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-18/firmware-binary-http-endpoint-get-apilogbin-for-fast-telemetry).

## Сведения

- Статус: завершена
- Завершена: 2026-07-26
- Проект Linear: RC car
- Метки: Feature

## Описание

## Проблема

Скачивание телеметрии через WebSocket + JSON крайне медленное:

* JSON раздувает 80-байтовый кадр до ~300 байт
* Пагинация по 200 кадров → 300 round-trips для 60k кадров
* cJSON сериализация float→string нагружает ESP32

## Решение

`GET /api/log.bin` — один HTTP-запрос, chunked transfer, сырые бинарные кадры (little-endian).

```
[4 bytes] uint32_t frame_count
[4 bytes] uint32_t frame_size  (80)
[frame_count × 80 bytes] raw TelemetryLogFrame
```

| Метрика | JSON/WS | Binary HTTP |
| -- | -- | -- |
| Размер (60k кадров) | ~18 МБ | ~4.1 МБ |
| Запросов | 300 | 1 |
| Нагрузка ESP32 | cJSON | memcpy |
| Время (WiFi AP) | минуты | ~7–16 сек |

## Реализация

1. HTTP handler в `http_server.cpp` — читает кадры из ring buffer, chunked response
2. JS в `app.js` — `fetch('/api/log.bin')`, парсинг `ArrayBuffer` через `DataView`, генерация CSV на клиенте

**Зависимости:** нет.

**Источник:** `projects/rc_vehicle/docs/improvement_ideas.md` — идея №5

## Комментарии

**Иван Хохлов, 2026-07-26:** Закрыто после аудита: бинарный endpoint `GET /api/log.bin` и клиентский разбор ответа уже реализованы.
