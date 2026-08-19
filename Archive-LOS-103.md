# LOS-103 — Firmware: harden UDP telemetry control and binary log CSV parsing

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-103/firmware-harden-udp-telemetry-control-and-binary-log-csv-parsing).

## Сведения

- Статус: завершена
- Завершена: 2026-07-09
- Проект Linear: RC car
- Метки: Bug

## Описание

## Context

During RC vehicle firmware bug sweep, two input/format handling defects were found and fixed in PR:

<pull-request id="0056d5ca-ff90-41e8-89d3-42c8d1993cc3" href="https://linear.app/lostpointer/review/fixfirmware-harden-telemetry-control-and-log-parsing-7aaa92755de4">DafeCpp/product_dev_course#217</pull-request>

## Problem

1. UDP telemetry control command `START <port> [hz]` parsed numeric tokens via `atoi()` and cast values to `uint16_t` / `uint8_t` before validation. Out-of-range values could wrap or truncate before the validator saw them.
2. Embedded Web UI CSV export for `GET /api/log.bin` trusted `frame_count`, `frame_size`, and event section metadata before checking that the downloaded `ArrayBuffer` contained enough bytes. A truncated or inconsistent binary log could throw from `DataView` reads instead of failing gracefully.

## Fix

* Parse UDP control numeric tokens with `strtol` and validate ranges before casting.
* Reject malformed/trailing UDP control tokens.
* Validate binary log `frameSize`, computed `framesEnd`, and event record size before reading frame/event fields.

## Acceptance Criteria

* Invalid UDP `START` commands with out-of-range `port` / `hz` return explicit JSON errors and cannot silently wrap/truncate.
* CSV export shows a controlled error for malformed or truncated `/api/log.bin` data instead of throwing during `DataView` reads.
* Host firmware tests and SIL pytest remain green.

## Validation

* `node --check projects/rc_vehicle/firmware/esp32_common/web/app.js`
* `cmake -B build -DCMAKE_BUILD_TYPE=Release`
* `cmake --build build -j$(nproc)`
* `./build/unit_tests` -> 825 passed
* SIL pytest -> 31 passed

## Связанные pull request и материалы

- [DafeCpp/product_dev_course#217](https://github.com/DafeCpp/product_dev_course/pull/217)

