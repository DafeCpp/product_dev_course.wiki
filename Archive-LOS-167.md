# LOS-167 — RC vehicle: мобильное приложение управления и телеметрии

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-167/rc-vehicle-mobilnoe-prilozhenie-upravleniya-i-telemetrii).

## Сведения

- Статус: завершена
- Завершена: 2026-08-17
- Проект Linear: RC car

## Описание

## Контекст

Вынесено из удаляемого `projects/rc_vehicle/docs/mobile-app-design.md` (draft от 2026-03-20).

## Предложение

Сделать кроссплатформенное Flutter-приложение для RC Vehicle:

* Drive screen в landscape с раздельным throttle/brake и steering;
* управление по WebSocket с keepalive 50 Hz;
* бинарная UDP-телеметрия 100 Hz, графики, запись и экспорт;
* экраны подключения, настройки стабилизации, IMU-калибровки и диагностики;
* опциональное gyro-steering и haptic feedback;
* reconnect с exponential backoff и локальным сбросом команд при потере соединения;
* отображение sequence gaps, packet loss, failsafe и состояния машины.

## Решения для уточнения

* подтвердить Flutter против существующего web UI/возможного native Android;
* согласовать фактические WS/UDP/REST протоколы с firmware;
* определить MVP: управление + телеметрия, без расширенных настроек;
* проверить ограничения background execution и сетевого доступа iOS/Android.

## Готово, когда

* Зафиксирован MVP и выбран стек.
* Протоколы и safety-поведение согласованы с firmware.
* Есть рабочий прототип подключения, управления и отображения телеметрии.
* Потеря связи не оставляет активную команду и корректно отображается пользователю.

## Связанные задачи

- Связаны: LOS-163, [LOS-161](Archive-LOS-161)
