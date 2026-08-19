# LOS-107 — firmware: извлечь общий код rc_vehicle и bench_controller в разделяемую библиотеку

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-107/firmware-izvlech-obshij-kod-rc-vehicle-i-bench-controller-v).

## Сведения

- Статус: завершена
- Завершена: 2026-07-11
- Проект Linear: Experiment Control

## Описание

В спайке <issue id="536a0f7f-34e1-4177-a47c-f0d9c6f1bb19" href="https://linear.app/lostpointer/issue/LOS-76/spike-mcu-kontur-upravleniya-klapanami-vybor-zheleza-prototip">LOS-76</issue> (`projects/bench_controller/firmware/`) сознательно **скопированы** из `projects/rc_vehicle/firmware/common/`, а не вынесены в общую библиотеку:

* `pid_controller.{hpp,cpp}` (копия + добавлен `SetIntegral()` для bumpless-переключения)
* `slew_rate.hpp` (копия, dt переведён в секунды)
* Паттерны, продублированные по образцу (не дословные копии, но та же логика): HAL-интерфейс платформы (`bench_platform.hpp` ← `vehicle_control_platform.hpp`), loop-driver с host-seam (`bench_control_loop` ← `vehicle_control_unified`), host-платформа для SIL (`tests/sim/host_platform` ← `stdio_platform`)

Решение копировать принято в плане спайка осознанно: шаринг либы между двумя несвязанными прошивками усложнил бы обе IDF-сборки ради ~200 строк, а API ещё не устоялся.

## Что сделать (когда спайк примут)

* Выделить `projects/firmware_common/` (или каталог внутри одного из проектов) с платформенно-независимыми примитивами: PID (с `SetIntegral`), slew-rate, возможно ramp/tick-stats
* Подключить в оба проекта: ESP-IDF (`idf_component_register` через общий sources.cmake / компонент) + host-CMake тестов обоих проектов
* `rc_vehicle::PidController` ← заменить на общий (внимание: у bench-версии расширенный API — обратная совместимость)
* Рассмотреть выделение общего HAL-паттерна — только если появится третий потребитель (критерий из плана <issue id="536a0f7f-34e1-4177-a47c-f0d9c6f1bb19" href="https://linear.app/lostpointer/issue/LOS-76/spike-mcu-kontur-upravleniya-klapanami-vybor-zheleza-prototip">LOS-76</issue>)

## Когда

После merge всех PR спайка <issue id="536a0f7f-34e1-4177-a47c-f0d9c6f1bb19" href="https://linear.app/lostpointer/issue/LOS-76/spike-mcu-kontur-upravleniya-klapanami-vybor-zheleza-prototip">LOS-76</issue> (иначе будет конфликтовать с активной разработкой bench_controller). Не блокирует ничего.

## Связанные pull request и материалы

- [refactor(firmware): share PID and slew-rate primitives](https://github.com/DafeCpp/product_dev_course/pull/223)

## Связанные задачи / продолжение

- LOS-76 — Spike ①: MCU-контур управления клапанами — выбор железа, прототип, supervisory-связка
- LOS-116 — Spike: инструменты отладки ATOS-контура — веб-интерфейс (ESP32) vs экран+кнопки (STM32)
- LOS-108 — bench-controller: STM32-таргет (bxCAN/FDCAN + RS485) — вторая платформа контура

