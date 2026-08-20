# LOS-166 — [EPIC] Firmware core: упростить архитектуру ядра и стабилизации без изменения поведения

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-166/epic-firmware-core-uprostit-arhitekturu-yadra-i-stabilizacii-bez).

## Сведения

- Статус: завершена
- Завершена: 2026-07-28
- Проект Linear: RC car
- Метки: Improvement

## Описание

## Контекст

Изначально задача покрывала только рефакторинг Drive Modes через Strategy и ModeTraits. После роста ядра проблема стала шире: ответственность за один управляющий тик распределена между `VehicleControlUnified`, `ControlLoopProcessor`, `ImuHandler`, Madgwick/TiltEstimator/VehicleEkf, `StabilizationManager`, `StabilizationPipeline`, drive-mode и Kids Mode логикой.

Платформонезависимое ядро `firmware/common` разрослось примерно до 15 тыс. строк. Крупнейшие узлы сложно изменять независимо: `ControlLoopProcessor` — около 700 строк, `StabilizationConfig` — около 660 строк, Madgwick — около 570 строк. Порядок вычислений, владельцев промежуточного состояния и источники pitch/roll/yaw/speed/slip приходится восстанавливать по реализации и длинным комментариям.

## Цель

Упростить архитектуру ядра управления и стабилизации, сохранив текущую математику, safety-поведение и внешние контракты.

Целевой поток одного тика:

1. входы и snapshot конфигурации;
2. оценка состояния;
3. выбор источника управления и drive-mode policy;
4. стабилизация и ограничения;
5. failsafe;
6. формирование PWM;
7. telemetry snapshot.

## Архитектурные принципы

* Ввести явные внутренние POD-контракты `ControlTickInput`, `VehicleStateEstimate`, `StabilizationInput` и `StabilizationOutput`.
* Использовать один неизменяемый snapshot конфигурации на весь тик.
* Оставить платформенные операции на границе `VehicleControlPlatform`; алгоритмы — в `firmware/common`.
* Разделить вычисления, mode policy и side effects.
* Сохранить текущий порядок failsafe и финального применения PWM.
* Не менять математику Madgwick, TiltEstimator, EKF и контроллеров в рамках этого эпика.
* Не менять WebSocket, NVS и telemetry wire/storage schemas.
* Не допускать динамических аллокаций, блокирующих операций и платформенных зависимостей в горячем пути 500 Гц.

## Декомпозиция

Из-за лимита задач Linear этапы ведутся чек-листом в этом umbrella-эпике. После освобождения лимита их можно вынести в дочерние задачи.

### 1. Data flow и контракты 500 Hz control tick

- [ ] Описать владельцев состояния, зависимости стадий и допустимые side effects.
- [ ] Зафиксировать входы/выходы каждой стадии.
- [ ] Добавить внутренние POD-типы для входа тика, оценки состояния и стабилизации.

### 2. State-estimation pipeline: IMU, orientation и EKF

- [ ] Разделить чтение/калибровку датчиков и оценку состояния.
- [ ] Скрыть порядок Madgwick, TiltEstimator, gravity compensation, EKF, ZUPT, motor model и NHC за единым интерфейсом.
- [ ] Сделать источники pitch, roll, yaw, speed, yaw rate, slip и forward acceleration явными.
- [ ] Сохранить текущую математику и поведение при отсутствии/устаревании магнитометра.

### 3. ControlLoopProcessor и владение состоянием

- [ ] Оставить в `ControlLoopProcessor` только оркестрацию явно названных стадий.
- [ ] Убрать скрытые межтиковые зависимости и разрозненные промежуточные поля.
- [ ] Передавать данные между стадиями через явные snapshots.
- [ ] Сохранить порядок calibration, auto-drive, stabilization, failsafe, PWM и telemetry.

### 4. Stabilization pipeline, config и Drive Modes

- [ ] Разделить вычисление stabilization correction, drive-mode policy и применение выходных ограничений.
- [ ] Устранить повторное чтение/копирование конфигурации в пределах одного тика.
- [ ] Сохранить структуру `StabilizationConfig` и NVS-совместимость.
- [ ] Сохранить исходный scope LOS-166: stateless `IDriveModeStrategy`, POD `ModeTraits`, стратегии Normal/Sport/Drift/Kids/DirectLaw и статический registry без аллокаций.
- [ ] Сделать контроллеры mode-agnostic; перенести Kids Mode preprocessing и mode defaults в соответствующую policy/strategy.
- [ ] Добиться, чтобы добавление режима требовало изменений только в strategy, enum и registry.

### 5. Regression и realtime budget

- [ ] Добавить golden/regression-сценарии: статика, разгон, поворот, занос, пропажа magnetometer, смена калибровки, переключение drive mode и failsafe.
- [ ] Сравнить выходы pipeline до и после рефакторинга.
- [ ] Подтвердить отсутствие динамических аллокаций и блокировок в горячем пути.
- [ ] На ESP32-S3 подтвердить период 2 мс без ухудшения текущего timing baseline.

## Общие критерии приёмки

* Верхнеуровневый control loop только оркестрирует явно названные стадии.
* Источник каждого элемента `VehicleStateEstimate` однозначен из интерфейсов.
* Между стадиями нет неявного доступа к mutable config/state.
* Существующие host-тесты проходят; новые regression-сценарии зелёные.
* Поведение Normal/Sport/Drift/Kids/DirectLaw и failsafe сохранено.
* Публичные WebSocket, NVS и telemetry-контракты не изменились.
* Производительность control loop измерена и не ухудшена.

## Вне объёма

Web UI, WebSocket handlers, изменение NVS-формата, переработка HAL-драйверов, настройка коэффициентов и изменение математических алгоритмов — кроме минимальной адаптации к новым внутренним контрактам.

## Связанные задачи

- Связаны: [LOS-245](Archive-LOS-245), [LOS-231](Archive-LOS-231), [LOS-221](Archive-LOS-221), [LOS-229](Archive-LOS-229), [LOS-232](Archive-LOS-232), [LOS-161](Archive-LOS-161), [LOS-23](Archive-LOS-23)
