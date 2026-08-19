# LOS-38 — FW-RF10: Replace Result<T,E> with std::expected (phase 1 — platform/protocol)

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-38/fw-rf10-replace-resultte-with-stdexpected-phase-1-platformprotocol).

## Сведения

- Статус: завершена
- Завершена: 2026-07-26
- Проект Linear: RC car
- Метки: Improvement

## Описание

## PR

<pull-request id="817ced34-e9dd-4266-a604-2d1870ca8924" href="https://linear.app/lostpointer/review/refactorfirmware-fw-rf10-replace-resultte-with-stdexpected-ca329226cd90">DafeCpp/product_dev_course#185</pull-request>

## Что сделано (Phase 1)

* `result.hpp` переписан как thin wrapper поверх `std::expected<T,E>`
* `Result<Unit, PlatformError>` → `std::expected<void, PlatformError>` для всех методов платформы
* `protocol::Result<T>` → `std::expected<T, ParseError>`
* Все call-site обновлены: `.has_value()` / `*` / `.error()`
* 813 тестов проходят

**Статус:** PR открыт, ожидает review/merge.

## Phase 2 (будущая задача)

Следующие цели для перевода:

* `IImuSensor::Read(ImuData&)` → `std::expected<ImuData, SensorError>`
* `IMagSensor::Read(MagData&)` → `std::expected<MagData, SensorError>`
* `SpiBus/SpiDevice::Init()/Transfer()` → `std::expected<void, SpiError>`
* `VehicleControlPlatform::LoadComOffset/SaveMagCalib/LoadMagCalib` → `std::expected`

**Файлы:** `common/result.hpp`, `common/protocol.hpp`, `common/vehicle_control_platform.hpp`

