# LOS-39 — FW-R18: drive_mode + stab_enabled marks in downloadable telemetry log

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-39/fw-r18-drive-mode-stab-enabled-marks-in-downloadable-telemetry-log).

## Сведения

- Статус: завершена
- Завершена: 2026-07-22
- Проект Linear: RC car
- Метки: Feature

## Описание

## PR

Актуальный PR: **#291** (заменяет закрытый без мержа #168 — старая ветка была срезана до миграции задач в Linear и до нескольких коммитов, тронувших те же файлы; см. коммит-сообщение #291 за деталями).

## Что сделано

В каждый кадр лога добавлены:

* `drive_mode` (uint8, 0=Normal..4=DirectLaw)
* `stab_enabled` (uint8, сырой мастер-флаг `stab_cfg_.enabled`)

**Размер кадра: 128 → 132 Б.** Свободный паддинг-байт к моменту реализации уже был занят `zupt_status`/`ekf_diverged` ([LOS-217](Archive-LOS-217), [LOS-233](Archive-LOS-233)) — премиса «влезет в паддинг без роста», описанная в #168, больше не верна. Рост безопасен: `/api/log.bin` пишет `frame_size` динамически, `static_assert` обновлён на 132. CSV-экспорт обновлён в обеих ветках (бинарной `/api/log.bin` и JSON `get_log_data`). `analyze_telemetry.py` тоже обновлён. 900 host-тестов зелёные, включая новый round-trip тест на неперекрытие полей.

**Мотивация:** при анализе FW-R17 (дрожание руля) не было видно, какой режим и стабилизация активны в каждом сэмпле.

**Статус:** PR #291 открыт, ожидает review/merge.

## Проверить на железе

- [ ] Скачать лог, убедиться что колонки `drive_mode`/`stab_enabled` корректно отражают режим и стабилизацию
- [ ] Снять лог в движении для проверки FW-R17 (нет дрожания на ходу)

**Файлы:** `common/telemetry_log.hpp`, `common/telemetry_builder.hpp/.cpp`, `common/control_loop_processor.cpp`, `esp32_s3/main/ws_command_handlers.cpp`, `esp32_common/web/app.js`, `tools/analyze_telemetry.py`

## Связанные задачи

- Связаны: [LOS-286](Archive-LOS-286), LOS-282, [LOS-252](Archive-LOS-252)
