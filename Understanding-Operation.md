## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) MMU_STATUS

Команда `MMU_STATUS` может предоставить массу информации о состоянии вашего MMU или помочь понять, как он в данный момент настроен, как будет работать и тем самым помочь в отладке большинства проблем.

### Параметры

> [!NOTE]  
> Совет: Часто полезно выполнить эту команду после изменения конфигурации с помощью `MMU_TEST_CONFIG` (или другой команды). Это поможет объяснить результат изменения

Давайте разберём полный вывод следующей команды:

```text
> MMU_STATUS SHOWCONFIG=1 DETAIL=1

Happy Hare v2.4 running ERCF v1.1sb with 9 gates (OPERATIONAL)
Servo in MOVE position, Encoder reads 0.0mm
Print state is INITIALIZED. Selector is HOMED. Tool T0 selected on gate #0
Gear stepper is at 100% and is not synced to extruder

Load Sequence
- Filament loads into gate by homing a maximum of 70.0mm ('gate_homing_max') to ENCODER
- Bowden is loaded with a fast 698.0mm ('calibration_bowden_length') move
- Extruder loads (synced) by homing a maximum of 50.0mm ('toolhead_homing_max') to TOOLHEAD SENSOR before moving the last 62.0mm ('toolhead_sensor_to_nozzle') to the nozzle

Unload Sequence
- Tip is always formed by '_MMU_FORM_TIP' macro and tip forming extruder current is 120%
- Extruder unloads (synced) by reverse homing a maximum 72.0mm ('toolhead_sensor_to_nozzle' + 'toolhead_unload_safety_margin') less reported park position to TOOLHEAD SENSOR, then (unsynced) the remaining 10.0mm ('toolhead_extruder_to_nozzle' - 'toolhead_sensor_to_nozzle') to exist extruder
- Bowden is unloaded with a short 15.0mm ('encoder_move_step_size') validation move before 643.0mm ('calibration_bowden_length' - 'gate_unload_buffer' - 'encoder_move_step_size') fast move
- Filament is stored by homing a maximum of 70.0mm ('gate_homing_max') to ENCODER and parking 23.0mm ('gate_parking_distance') in the gate

Selector touch (stallguard) is DISABLED - blocked gate recovery is not possible
Persistence: All state is persisted across restarts
MMU has an encoder. Non essential move validation is ENABLED
Runout/Clog detection is AUTOMATIC (13.6mm runout), EndlessSpool is ENABLED
SpoolMan is ENABLED. Sensors: TOOLHEAD (Empty), MMU_GATE (Disabled), EXTRUDER (Disabled),
Logging: Console 1(INFO), Logfile 4(STEPPER), Visual 2(SHORT), Statistics 1(ON)

Gates: |#0 |#1 |#2 |#3 |#4 |#5 |#6 |#7 |#8 |
Tools: |T0 | . |T2 |T1+|T4 |T5 |T6 |T7 |T8 |
Avail: | B | . | S | ? | B | . | ? | . | S |
Selct: | * |-------------------------------- T0

MMU [T0] >.. [En] ....... [Ex] .. [Ts] .. [Nz] UNLOADED 0.0mm (e:0.0mm)

Tool/gate mapping and EndlessSpool groups:
T0 -> Gate #0(*) Group_0: 0(*) > 4(*) > 5( ) [SELECTED]
T1 -> Gate #3(?) Group_1: 3(?) > 8(*) > 1( )
T2 -> Gate #2(*) Group_2: 2(*)
T3 -> Gate #3(?) Group_1: 3(?) > 8(*) > 1( )
T4 -> Gate #4(*) Group_0: 4(*) > 5( ) > 0(*)
T5 -> Gate #5( ) Group_0: 5( ) > 0(*) > 4(*)
T6 -> Gate #6(?) Group_3: 6(?)
T7 -> Gate #7( ) Group_4: 7( )
T8 -> Gate #8(*) Group_1: 8(*) > 1( ) > 3(?)

MMU Gates / Filaments:
Gate #0(*) -> T0, Status: Buffered, Material: ASA, Color: 95DC34, SpoolID: 3 [SELECTED]
Gate #1( ) -> ?, Status: Empty, Material: PTEG, Color: DCDA34, SpoolID: 2
Gate #2(*) -> T2, Status: Available, Material: PLA, Color: 8CDFAC, SpoolID: 1
Gate #3(?) -> T1,T3, Status: Unknown, Material: TPU, Color: dc6834, SpoolID: 22
Gate #4(*) -> T4, Status: Buffered, Material: PLA, Color: blue, SpoolID: 5
Gate #5( ) -> T5, Status: Empty, Material: PLA, Color: indigo, SpoolID: 6
Gate #6(?) -> T6, Status: Unknown, Material: PETG, Color: ffffff, SpoolID: 7
Gate #7( ) -> T7, Status: Empty, Material: ABS, Color: back, SpoolID: 8
Gate #8(*) -> T8, Status: Available, Material: ABS, Color: black, SpoolID: 9
```

Давайте пройдёмся по секциям

### Базовая информация о состоянии

Первая секция сообщает о текущем operational health MMU. Здесь у нас MMU ERCF v1.1 с модификациями springy и binky, работающий на Happy Hare v2.4 и управляющий 9 гейтами. MMU operational, что означает, что он не отключён (`MMU ENABLE=0`). Показана текущая позиция сервопривода и показание энкодера (если установлен). Состояние печати отражает, что делает MMU относительно печати. Если не печатает, скорее всего будет 'idle', но здесь блок только что был 'initialized' либо при загрузке, либо через одну из команд сброса (например, `MMU_RESET`). Как указано в текстовой графике позже и в карте tool-to-gate, объяснённой далее, T0 выбран на ожидаемом гейте #0. Наконец, шаговый двигатель шестерни или привода филамента в данный момент не синхронизирован с экструдером и работает на 100% от настроенного тока.

```text
Happy Hare v2.4 running ERCF v1.1sb with 9 gates (OPERATIONAL)
Servo in MOVE position, Encoder reads 0.0mm
Print state is INITIALIZED. Selector is HOMED. Tool T0 selected on gate #0
Gear stepper is at 100% and is not synced to extruder
```

### Последовательность загрузки

Последовательность загрузки филамента полностью модифицируется через настройки в `mmu_parameters.cfg`. Эти настройки расшифрованы здесь на английском. Ваше описание, вероятно, будет отличаться — существует множество способов настройки Happy Hare. По сути, есть три этапа загрузки: (1) филамент загружается в гейт к началу боудена с использованием опорного сенсора; (2) филамент перемещается к концу боудена, часто максимально быстро; (3) филамент загружается в экструдер и к соплу максимально точно. Именно последний этап самый сложный и обычно включает установление точки хоуминга как можно ближе к соплу. Цель — чтобы филамент точно совпал с соплом без подтёков, готовый продолжить печать.

```text
Load Sequence
- Filament loads into gate by homing a maximum of 70.0mm ('gate_homing_max') to ENCODER
- Bowden is loaded with a fast 698.0mm ('calibration_bowden_length') move
- Extruder loads (synced) by homing a maximum of 50.0mm ('toolhead_homing_max') to TOOLHEAD SENSOR before moving the last 62.0mm ('toolhead_sensor_to_nozzle') to the nozzle
```

### Последовательность выгрузки

Аналогично загрузке, последовательность также модифицируется через параметры в `mmu_parameters.cfg`. Выгрузка также более сложна и подвержена ошибкам. Есть четыре этапа выгрузки: (1) формируется кончик на конце филамента либо через быструю последовательность перемещений, манипулирующих расплавленным пластиком в копьеподобный кончик, либо через резку филамента. Процедура может опционально контролироваться слайсером при печати, но также (и должна) контролироваться Happy Hare вне печати. Процедура настолько нюансирована, что вынесена во внешний gcode-макрос. Предоставлены отдельные макросы для формирования и резки кончика; (2) экструдер выгружает филамент, используя лучшие доступные сенсоры и синхронизацию двигателей шестерни/экструдера, чтобы гарантировать выход филамента из захвата экструдера, но не более того; (3) боуден выгружается (показано здесь с опциональным проверочным безопасным перемещением энкодера) быстрым перемещением до точки непосредственно перед точкой хоуминга гейта; (4) где он выполняет хоуминг и затем хранится в точном заданном месте.

```text
Unload Sequence
- Tip is always formed by '_MMU_FORM_TIP' macro and tip forming extruder current is 120%
- Extruder unloads (synced) by reverse homing a maximum 72.0mm ('toolhead_sensor_to_nozzle' + 'toolhead_unload_safety_margin') less reported park position to TOOLHEAD SENSOR, then (unsynced) the remaining 10.0mm ('toolhead_extruder_to_nozzle' - 'toolhead_sensor_to_nozzle') to exist extruder
- Bowden is unloaded with a short 15.0mm ('encoder_move_step_size') validation move before 643.0mm ('calibration_bowden_length' - 'gate_unload_buffer' - 'encoder_move_step_size') fast move
- Filament is stored by homing a maximum of 70.0mm ('gate_homing_max') to ENCODER and parking 23.0mm ('gate_parking_distance') in the gate
```

### Статус функций и сенсоров

Эта секция перечисляет конфигурацию большинства функций Happy Hare и статус и доступность различных сенсоров

```text
Selector touch (stallguard) is DISABLED - blocked gate recovery is not possible
Persistence: All state is persisted across restarts
MMU has an encoder. Non essential move validation is ENABLED
Runout/Clog detection is AUTOMATIC (13.6mm runout), EndlessSpool is ENABLED
SpoolMan is ENABLED. Sensors: TOOLHEAD (Empty), MMU_GATE (Disabled), EXTRUDER (Disabled),
Logging: Console 1(INFO), Logfile 4(STEPPER), Visual 2(SHORT), Statistics 1(ON)
```

### Представление гейтов MMU и позиции филамента

Текстовое графическое представление, вероятно, уже знакомо. Оно изображает каждый из физических гейтов вашего MMU, (логические) инструменты, которые поддерживаются этим гейтом, а также доступность филамента и текущий выбранный инструмент/гейт. Символы доступности: `B` — филамент доступен из буфера, `S` — филамент доступен при вытягивании с катушки, `.` — гейт пуст и `?` — Happy Hare не уверен в статусе. Обратите внимание, что наличие сенсоров перед гейтом, а также их использование позволит Happy Hare со временем заполнить пробелы. Если вы видите `W` для одного из гейтов, это означает, что вы настроили функциональность `endless_spool_eject_gate` и это назначенный гейт «отходов».

Графика позиции филамента показывает различные сенсоры вдоль пути филамента, текущее направление и приблизительное расположение филамента. Измерение расстояния — это обычно расстояние от «концевика» гейта при загрузке и от сопла при выгрузке.

```text
Gates: |#0 |#1 |#2 |#3 |#4 |#5 |#6 |#7 |#8 |
Tools: |T0 | . |T2 |T1+|T4 |T5 |T6 |T7 |T8 |
Avail: | B | . | S | ? | B | . | ? | . | S |
Selct: | * |-------------------------------- T0

MMU [T0] >.. [En] ....... [Ex] .. [Ts] .. [Nz] UNLOADED 0.0mm (e:0.0mm)
```

### Маппинг инструментов/гейтов

Это подробно описано в команде `MMU_REMAP_TTG`, но показывает, из какого гейта загружается филамент при загрузке конкретного инструмента командой `Tx`. `*`/`?`/` ` повторяет доступность филамента в этом гейте. Группы поддерживаются функцией EndlessSpool: если филамент заканчивается на текущем назначенном гейте, инструмент будет автоматически переназначен на следующий гейт в группе, содержащей филамент (все функции и переопределения M220/M221 будут перенесены, потому что это выглядит как один и тот же инструмент). Карта Tool to Gate или TTG и EndlessSpool — мощные функции, позволяющие запускать задания печати, не задумываясь, хватит ли филамента для завершения, или позволяющие перепечатать с использованием gcode, созданного когда катушки были загружены в другом порядке.

```text
Tool/gate mapping and EndlessSpool groups:
T0 -> Gate #0(*) Group_0: 0(*) > 4(*) > 5( ) [SELECTED]
T1 -> Gate #3(?) Group_1: 3(?) > 8(*) > 1( )
T2 -> Gate #2(*) Group_2: 2(*)
T3 -> Gate #3(?) Group_1: 3(?) > 8(*) > 1( )
T4 -> Gate #4(*) Group_0: 4(*) > 5( ) > 0(*)
T5 -> Gate #5( ) Group_0: 5( ) > 0(*) > 4(*)
T6 -> Gate #6(?) Group_3: 6(?)
T7 -> Gate #7( ) Group_4: 7( )
T8 -> Gate #8(*) Group_1: 8(*) > 1( ) > 3(?)
```

### Карта гейтов

Наконец, эта секция отображает то, что Happy Hare называет картой гейтов. Каждый гейт может иметь настроенную информацию о том, что загружено (технически он может иметь информацию, даже если гейт в данный момент пуст). Эта информация используется в различных функциях и визуализации UI, но также доступна вам через переменные принтера `printer.mmu.*` для использования в вашем пользовательском gcode.

Карта гейтов в настоящее время состоит из: (1) доступность филамента, (2) тип материала филамента, (3) цвет филамента в формате имени цвета W3C или в формате RGB, (4) ID катушки spoolman. Если spoolman включён, материал и цвет автоматически извлекаются из базы данных spoolman. Обратите внимание, что прямой способ управления картой гейтов — через команду `MMU_GATE_MAP`.

```text
MMU Gates / Filaments:
Gate #0(*) -> T0, Status: Buffered, Material: ASA, Color: 95DC34, SpoolID: 3 [SELECTED]
Gate #1( ) -> ?, Status: Empty, Material: PTEG, Color: DCDA34, SpoolID: 2
Gate #2(*) -> T2, Status: Available, Material: PLA, Color: 8CDFAC, SpoolID: 1
Gate #3(?) -> T1,T3, Status: Unknown, Material: TPU, Color: dc6834, SpoolID: 22
Gate #4(*) -> T4, Status: Buffered, Material: PLA, Color: blue, SpoolID: 5
Gate #5( ) -> T5, Status: Empty, Material: PLA, Color: indigo, SpoolID: 6
Gate #6(?) -> T6, Status: Unknown, Material: PETG, Color: ffffff, SpoolID: 7
Gate #7( ) -> T7, Status: Empty, Material: ABS, Color: back, SpoolID: 8
Gate #8(*) -> T8, Status: Available, Material: ABS, Color: black, SpoolID: 9
```
