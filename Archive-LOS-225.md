# LOS-225 — ImuCalibData: gravity_vec и accel_forward_vec в разных системах отсчёта

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-225/imucalibdata-gravity-vec-i-accel-forward-vec-v-raznyh-sistemah).

## Сведения

- Статус: завершена
- Завершена: 2026-07-22
- Проект Linear: RC car
- Метки: Bug

## Описание

Технический долг, выявленный при разборе <issue id="741e07f8-cddf-4bd3-9691-28a6f3ce4129" href="https://linear.app/lostpointer/issue/LOS-214/auto-test-manyovry-start-test-mashina-ne-razgonyaetsya-target-accel">LOS-214</issue>. **Функционального бага сейчас нет** — это несогласованность конвенций, которая является граблями для будущих правок.

## Суть

После <issue id="741e07f8-cddf-4bd3-9691-28a6f3ce4129" href="https://linear.app/lostpointer/issue/LOS-214/auto-test-manyovry-start-test-mashina-ne-razgonyaetsya-target-accel">LOS-214</issue> два поля `ImuCalibData` определены в разных кадрах:

* `gravity_vec` — **сырое** направление гравитации в СК датчика (нормализованное среднее показание в покое, `Finalize()`).
* `accel_forward_vec` — ось «вперёд» в кадре **после** `Apply()`, где покой приведён к `(0,0,±1)` (ортогонализуется относительно `RestDownVec()`).

Причина расхождения в том, что `Finalize()` кладёт в `accel_bias` всю статику осей X/Y, включая проекцию гравитации при наклонном монтаже. Поэтому bias-скорректированный покой равен `(0,0,±1)` и не совпадает с `gravity_vec` — это уже описано в комментарии `control_components.cpp:76-81`.

Ровно на этой путанице возник баг <issue id="741e07f8-cddf-4bd3-9691-28a6f3ce4129" href="https://linear.app/lostpointer/issue/LOS-214/auto-test-manyovry-start-test-mashina-ne-razgonyaetsya-target-accel">LOS-214</issue> (мусорная ось «вперёд») и регресс, найденный на ревью PR #278 (офсет −0.139g в покое при наклоне 8°).

## Почему это НЕ ломает ориентацию сейчас

`MadgwickFilter::SetVehicleFrame` (`madgwick_filter.cpp:252-258`) сам ортогонализует переданный `forward_vec` относительно `gravity_vec`, поэтому устойчив к тому, в каком кадре пришла ось.

Проверено численно для наклона монтажа 8°:

|  | до проекции | после проекции в SetVehicleFrame |
| -- | -- | -- |
| расхождение старого и нового forward | 1.269° | **0.0000°** |
| ошибка относительно истинной оси | — | 0.0000° (оба) |

То есть результирующая `X_veh` одинакова и точна. Первоначальная формулировка в PR #278 («расхождение равно углу наклона монтажа») была завышенной оценкой.

## Что сделать

* Задокументировать в `imu_calibration.hpp` кадр каждого поля `ImuCalibData` — сейчас это нигде не сказано, и `SetVehicleFrame` в `orientation_filter.hpp:60` описывает оба вектора как «в СК датчика в момент калибровки», что для `accel_forward_vec` уже неверно.
* Решить, приводить ли оба поля к одному кадру. Вариант: хранить `gravity_vec` тоже пост-`Apply` — но он используется как опора Madgwick, который получает **сырой** accel (`control_components.cpp:76-81`), так что менять его нельзя без правки фильтра. Возможно, правильнее хранить оба кадра явно.
* Добавить регресс-тест на корректность vehicle frame при наклонном монтаже — сейчас такого теста нет, расхождение конвенций поймать нечем. Заготовка расчёта есть в разборе PR #278.

## Ссылки

* PR #278 — <pull-request id="4d0dee2d-e518-49a7-aa15-e058e36d1990" href="https://linear.app/lostpointer/review/fixrc-ne-sryvat-avto-manyovry-lozhnym-otryvom-los-214-2a766159bdc5">DafeCpp/product_dev_course#278</pull-request>
* `common/imu_calibration.{hpp,cpp}`, `common/madgwick_filter.cpp:235+`, `common/control_components.cpp:76-81`

## Связанные pull request и материалы

- [Document IMU calibration vector frames and add LOS-225 SetVehicleFrame test](https://github.com/DafeCpp/product_dev_course/pull/293)

## Связанные задачи / продолжение

- LOS-215 — Kids Mode: throttle почти всегда обрезается независимо от силы нажатия газа
- LOS-214 — Auto-test манёвры (start_test): машина не разгоняется, target_accel игнорируется
- LOS-227 — Валидация accel_bias не различает дефект датчика и наклон монтажа (предел 30°)

