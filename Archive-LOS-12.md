# LOS-12 — Firmware: Kids Mode Phase 3 — NVS storage for kids_mode config

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-12/firmware-kids-mode-phase-3-nvs-storage-for-kids-mode-config).

## Сведения

- Статус: завершена
- Завершена: 2026-07-26
- Проект Linear: RC car
- Метки: Feature

## Описание

## Контекст

Kids Mode Phase 1 (MVP) реализован. После Phase 2 (WebSocket API) — сохранение конфига в NVS.

## Задачи

* Обновить `stabilization_config_nvs.hpp` для сохранения/загрузки `kids_mode`
* Реализовать миграцию конфига v2 → v3 (добавлено поле `kids_mode` в версии 3)
* Проверить что после прошивки новой версии старый конфиг мигрируется корректно

**Файлы:** `projects/rc_vehicle/firmware/esp32_common/stabilization_config_nvs.cpp`

**Источник:** `projects/rc_vehicle/docs/kids_mode_implementation_phase1.md` — Phase 3

## Комментарии

**Иван Хохлов, 2026-07-26:** Закрыто после аудита: конфигурация Kids Mode сохраняется в NVS; миграции формата конфигурации присутствуют.

## Связанные задачи

- Связаны: [LOS-161](Archive-LOS-161), LOS-171
