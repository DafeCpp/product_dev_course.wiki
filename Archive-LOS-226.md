# LOS-226 — События старта/остановки авто-процедур пишутся с ts_ms = 0

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-226/sobytiya-startaostanovki-avto-procedur-pishutsya-s-ts-ms-0).

## Сведения

- Статус: завершена
- Завершена: 2026-07-18
- Проект Linear: RC car
- Метки: Bug

## Описание

Диагностическая дырка, обнаруженная при разборе [LOS-214](Archive-LOS-214). Не влияет на управление, но напрямую мешает разбирать прогоны по логам.

## Симптом

В `test_runs/telemetry_log_auto_forward_2.csv` четыре запуска `start_test` — и **ни одного события** `TestStart`. Есть только один `TestDone`. При разборе [LOS-214](Archive-LOS-214) это выглядело как «тесты не запускались», и на объяснение странности ушло время.

## Причина

События старта и остановки пушатся с жёстко зашитым `ts_ms = 0`, потому что точка входа (WS-команда) не знает времени тика:

```
common/auto_drive_coordinator.cpp:127  TrimCalibStart      {0, ...}
common/auto_drive_coordinator.cpp:143  ComCalibStart       {0, ...}
common/auto_drive_coordinator.cpp:153  TestStart           {0, ...}
common/auto_drive_coordinator.cpp:165  SpeedCalibStart     {0, ...}
common/auto_drive_coordinator.cpp:175-186  *Failed / TestStopped (StopAll)  {0, ...}
common/calibration_manager.cpp:52      ImuCalibStart (auto-forward)     {0, ...}
```

Реальную метку получают только события **завершения** — они пушатся из `Update()`, где есть `input.ts_ms`:

```
common/auto_drive_coordinator.cpp:50,66,85,103   {input.ts_ms, ...}
common/calibration_manager.cpp:135,171,177       {now_ms, ...}
```

Итог: события с `ts = 0` либо схлопываются в начало таймлайна, либо теряются при сшивке с кадрами телеметрии по времени.

## Что сделать

Кэшировать `ts_ms` из последнего `Update()` в `AutoDriveCoordinator` — ровно так, как там уже сделано с `last_rc_active_` (появилось в [LOS-214](Archive-LOS-214)) — и проставлять его во все события старта/остановки. Аналогично для `CalibrationManager::StartAutoForwardCalibration`.

Тест: после старта процедуры событие в логе имеет ненулевую метку, монотонно не меньшую предыдущего кадра.

## Почему не сделано в LOS-214

PR #278 пережил пять раундов ревью и заметно вырос за рамки исходной задачи; расширять его дальше диагностикой было бы неправильно.

Практическое следствие: при проверке [LOS-214](Archive-LOS-214) на железе подтвердить пару `TestStart → TestDone` по таймлайну не получится — до этой правки ориентироваться придётся на `test_marker` и события завершения.

## Связанные задачи

- Связаны: [LOS-213](Archive-LOS-213), [LOS-214](Archive-LOS-214), [LOS-228](Archive-LOS-228)
