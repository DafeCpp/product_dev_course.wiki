# LOS-286 — Kids Mode: выключение стабилизации (enabled=false) не отключает лимитеры Kids — газ по-прежнему режется вдвое

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-286/kids-mode-vyklyuchenie-stabilizacii-enabledfalse-ne-otklyuchaet).

## Сведения

- Статус: завершена
- Завершена: 2026-08-04
- Проект Linear: RC car
- Метки: Bug

## Описание

## Симптом

В дневном заезде 02.08.26 стабилизация была выключена на ходу (`enabled: true → false`, снапшот конфига на ts 77346), чтобы понять, кто режет газ в Kids. Поведение газа при этом **не изменилось**: отношение `cmd_throttle / rc_throttle` осталось ровно 0.500 в зоне срезания — до выключения, после выключения и после дополнительного отключения `adaptive`/`pitch_comp` (фазы A/B/C в логе).

Это сбивает с толку при диагностике: выключатель, который выглядит как «отключить всю стабилизацию», отключает только аддитивные контуры, а мультипликативные ограничители Kids продолжают работать.

## Корень

Ограничители Kids не смотрят ни на `cfg.enabled`, ни на `stabilization_weight`:

* `common/kids_mode_processor.hpp:73` — `IsActive()` проверяет **только** режим:

  ```cpp
  bool IsActive(const StabilizationConfig& cfg) const noexcept {
    return cfg.mode == DriveMode::Kids;
  }
  ```
* `common/stabilization_pipeline.cpp::Process` вызывает `kids_processor_.Process(...)` и `ApplySpeedLimit(...)` по флагу режима `policy.apply_input_limits`, без проверки `cfg.enabled`.
* Для сравнения, аддитивные стадии выключаются корректно: `PitchCompensator::Process` и `SlipAngleController::Process` начинаются с `if (input.stabilization_weight <= 0.0f) return;`.

Отсюда и наблюдаемая картина: при `enabled = false` вес уходит в 0, pitch-компенсация пропадает (в логе `cmd/rc` становится *ровно* 0.5 без аддитивной добавки), а `throttle_limit`, `reverse_limit`, `steering_limit`, anti-spin, accel-limit и speed limiter продолжают действовать.

## Что нужно

Определиться с семантикой `stabilization.enabled` и сделать её единой:

* либо `enabled = false` — это «сырой проход команды», и тогда лимитеры Kids тоже должны отключаться (и это стоит явно отразить в UI, потому что для детского режима это снятие защиты);
* либо `enabled` относится только к контурам стабилизации, а лимитеры Kids — отдельная подсистема со своим переключателем, и тогда UI не должен создавать впечатление, что выключено всё.

Первый вариант опаснее (ребёнок остаётся без ограничителя скорости по одному тумблеру), поэтому предпочтительнее второй — с отдельным флагом и понятной подписью.

Связано: <issue id="370fc47c-ac23-491b-9459-3cfa56594248" href="https://linear.app/lostpointer/issue/LOS-285/kids-mode-speed-limiter-postoyanno-visit-na-potolke-50percent-i-delaet">LOS-285</issue> (сам speed limiter), <issue id="f6689f02-7a68-426f-bb31-490a6f160776" href="https://linear.app/lostpointer/issue/LOS-213/testovyj-zapusk-mashinki">LOS-213</issue> (дневной заезд 02.08.26).

## Связанные pull request и материалы

- [fix(rc-vehicle): отделить ограничители Kids от stabilization.enabled (LOS-286)](https://github.com/DafeCpp/product_dev_course/pull/320)

## Связанные задачи / продолжение

- LOS-39 — FW-R18: drive_mode + stab_enabled marks in downloadable telemetry log
- LOS-40 — FW-R19: Config snapshot as event in telemetry (stab params at run start/change)
- LOS-213 — Тестовый запуск машинки
- LOS-285 — Kids Mode: speed limiter постоянно висит на потолке −50% и делает кривую газа немонотонной — «плохо едет вперёд»
- LOS-13 — Firmware: Kids Mode Phase 4 — telemetry integration (anti_spin_active, kids_mode status)
- LOS-287 — SIL: модель шума/тряски дороги в sensors.py, откалиброванная по логам заездов

