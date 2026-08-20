# LOS-14 — Firmware: Kids Mode unit tests — KidsModeConfig, KidsModeProcessor

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-14/firmware-kids-mode-unit-tests-kidsmodeconfig-kidsmodeprocessor).

## Сведения

- Статус: завершена
- Завершена: 2026-07-26
- Проект Linear: RC car
- Метки: Feature

## Описание

## Задачи

### Unit-тесты (GTest)

* `KidsModeConfig::IsValid()` — валидация граничных значений
* `KidsModeConfig::Clamp()` — зажим параметров в допустимый диапазон
* `KidsModeConfig::ApplyPreset()` — Toddler/Child/Preteen пресеты
* `KidsModeProcessor::Process()` — throttle/steering limit, slew rate, anti-spin

### Integration-тесты

* Переключение режима Normal → Kids → Normal
* Применение лимитов throttle и steering
* Срабатывание anti-spin при превышении slip angle

**Файл тестов:** `projects/rc_vehicle/firmware/tests/`

**Источник:** `projects/rc_vehicle/docs/kids_mode_implementation_phase1.md` — Testing TODO

## Комментарии

**Иван Хохлов, 2026-07-26:** Закрыто после аудита: `test_kids_mode.cpp` покрывает валидацию, пресеты, лимитеры и runtime-переключение Kids Mode.

## Связанные задачи

- Связаны: LOS-171
